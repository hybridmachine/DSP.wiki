1. Split signal and synthesis views into separate views so the synthesis can be clearly seen in relation to the signal. Make overlay on one graph an option

2. Fix histogram (I don't think in FFT mode that it is showing the frequency breakdown correctly)

3. Implement high/low pass filtering for FFT

4. Implement notch filtering for FFT

5. Break out signal processor into streaming process that opens a streaming in and out set of sockets and provides a REST api to control filtering and get statistics. This will allow any type of client to connect, of which one will be our signals and transforms UI.

