# Current workflow
## Setup
I'll assume you have some computer device with an attached webcam (e.g. Raspberry Pi or a laptop).

The main script is [src/app.py](src/app.py). This script will stream video from your webcam (or a file), black out all "non-moving" pixels in each frame, and write the modified video to a file.

Because this script technically works with both a live camera input and an input video file, I'll call this input the video "source" from now on.

## Multithreading
### Why multithreading?
Since this script both reads video from a camera and writes video to a file, it's best that we make the I/O non-blocking. If we had to run everything *synchronously*, it would look something like:
1. Read frame from video,
2. Then process the video,
3. Then write that frame to a file,
4. Then repeat steps 1-4 until program is terminated.

However, reading a frame from the video comes with some overhead. The main thread would block until the next frame is ready, wasting CPU time that could be spent on processing. Same goes for writing a frame to a file.

### The different threads I use
The solution is running multiple threads. We run one thread each for:
- "Reader": Reading frames from the video source.
- "MotionDetector": Processing the video.
- "Writer": Writing frames to an output file.
- (plus the main thread which watches over these child threads).

This lets the python interpreter reduce the idle time of the CPU (we are only using a single CPU here since python will *not* use multiple cores when multithreading; I did explore multiprocessing but found that the inter-process communication overhead negated the potential benefit of using multiple cores, though there's still potential here).

### Queues
I use queues to share data between these threads:
- "Reading queue": One queue that the Reader puts frames onto, and the MotionDetector pops frames from.
- "Writing queue": Another queue that the MotionDetector puts modified frames onto, and the Writer pops frames from.

### Stop signal
While developing this, it's most convenient for me to be able to terminate the program with a keyboard interrupt (as opposed to pre-determining a timeout). However, the multithreading caused problems here, with the different threads failing to exit properly due to resources not being used up properly (e.g. all the data needs to be flushed from the queues before we can exit), or the keyboard interrupt only being received by the main thread but not being passed down to the child threads.

My solution to *gracefully* terminate the program is to use a signal. When the main thread receives an interrupt, it sets a stop signal. Each child thread stores a reference to this signal, and checks its status at every iteration. If a child thread sees that the stop signal is set, it cleans up appropriately (e.g. the Writer flushes all of the existing frames in the writing queue to the output file).

### Ends of queues
One issue with this stop signal is that the Writer could flush "all" of the writing queue before the MotionDetector has pushed its last frame onto the queue. If this occurs, then the Writer will have already terminated, meaning nothing will remove that last frame from the writing queue, causing the program to hang indefinitely. A similar problem could occur with the reading queue.

One solution could have been to have the MotionDetector simply pop all of the frames in the writing queue once it received the stop signal. However, this could lead to losing hundreds of frames of data, which just seemed unnecessary.

My solution ended up being to just use some sentinel value, `None`, to indicate the end of the queue. The Writer will then only exit once it pops that `None` in the queue, and the MotionDetector will similarly only exit when it sees a `None` in the reading queue (pushed there by the `Reader`).

This means the program should typically terminate like so:
1. Main thread receives keyboard interrupt.
2. Main thread sets stop signal.
3. Reader closes video source and puts last frames onto reading queue, finishing with a `None`, and exits.
4. MotionDetector keeps processing frames from reading queue and placing modified frames onto writing queue until it pops a `None` from the reading queue. It then pushes a `None` onto the writing queue, and exits.
5. Writer keeps writing frames from the writing queue until it sees `None`. It closes its output file, and exits.
6. Main thread exits now that every child thread has joined.

### "Smart" flushing queue
*Note that this system was designed for a **file** input, not a live webcam input. If this smart flushing occurs for the live webcam, then that means things are running too slowly!*

When reading from video file, the Reader can easily read *many more frames than can be processed*. This means the reading queue could fill up entirely, which then grinds things to a halt as the reading queue starts blocking the reading thread and wasting CPU time on sleeping.

My solution to this was to use a "smart" sleeping schedule for the Reader. When the Reader detects that its queue is >90% full, I let the Reader sleep for some time so it can let the MotionDetector thread make more use of the CPU. However, we need to figure out *how long* to sleep. If we sleep for too long, then the MotionDetector could entirely drain the reading queue before the Reader starts back up, meaning no work will be done for some time! Too little sleep and we're probably introducing (admittedly very little) inefficiency in having to constantly sleep and switching between threads). The ideal sleep time would end with the reading queue being *near*-empty, but this time will obviously depend on factors such as the hardware being used, the resolution of the video, etc. 

I therefore use that "smart" sleeping. I set some arbitrary thresholds for the "sweet spot" of how full the queue should be when the Reader ends its sleep, somewhere between 5-15% full. If the Reader ends its sleep with the queue being emptier than 5%, then the sleep time is reduced by some arbitrary factor. If the Reader ends its sleep with the queue being fuller than 15%, the sleep time is increased slightly. I also added an extra edge case where if the queue size ends up being <=2 frames (again arbitrary), then the sleep time is reduced more drastically, so we can more quickly find the ideal sleep time.
 
As a sidenote, python's `Queue.qsize()` method only *approximates* the queue's size, which is why I allow some leeway in my chosen thresholds (see [the docs](https://docs.python.org/3/library/queue.html#queue.Queue.qsize)).

Also, as I mentioned before, this system *should not occur when using a webcam input*. This would mean that the processing and writing cannot keep up with the reading, i.e. the program is not realtime. We would not want to pause reading from a webcam, since that means we're losing actual data for that time period!

### Main thread sleeping
Similar to the Reader thread sleeping when its buffer is being drained, my main thread sleeps for 5 seconds every iteration of its main loop. I do this since the main thread is purely there to watch out for a stop signal/interrupt and let the child threads know. If I had no sleep inside of the main thread, it would needlessly query all of its child threads' statuses many times a second, wasting CPU time.