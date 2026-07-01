Pipeweaver can adjust the buffer size of the audio processing graph, allowing you to tune the trade-off between latency and performance.

### Default
By default, Pipeweaver defers buffer size management to PipeWire (shown as “PipeWire Configured” in the UI). PipeWire negotiates appropriate buffer sizes between hardware and software in the processing graph and may dynamically adjust them based on current system demands. This typically results in optimal CPU usage, at the potential cost of increased latency.

### Customising
Pipeweaver also allows manual control over buffer size via a selection menu of predefined values. The buffer defines how much audio is collected before processing occurs, measured in frames.

Smaller buffer sizes reduce latency but increase CPU usage. If the system cannot process audio fast enough to keep up with incoming buffers, you may experience audio glitches, dropouts, or distortion.

As a general guideline, values below 512 frames should only be used for low-latency or real-time use cases (such as live monitoring), and may require a well-optimised system.