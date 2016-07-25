evio library
=============

Introduction
-------------
evio is the non-blocking io library written by pure Java.
Non-blocking socket, pipe, IPC message que and timer APIs are supported.

Example
----------
```bash

class ClientTask extends EvTask {

	EvSocket _sock1;
	
	@Override
	public void OnMsgProc(EvMsg msg) {
		if (msg.msgId == EVM_INIT) {
			// Eevnt loop task init...
			_sock1 = new EvSocket();
			_sock1.open(EvSocket.SOCKET_TCP, new EvSocket.Listener() {

				@Override
				public void OnSocketEvent(EvSocket sockobj, int event) {
					if (event == EvSocket.EVT_READ) {
						// tcp read event
						ByteBuffer bf = ByteBuffer.allocate(128);
						sockobj.recv(bf);
						
					} else if (event == EvSocket.EVT_CONNECTED) {
						// tco connected
					} else if (event == EvSocket.EVT_CLOSED) {
						// tcp disconnected
						_sock1.close();
					}
				}
			});
			_sock1.connect("127.0.0.1", 9090);
		} else if (msg.msgId == EVM_CLOSE) {
			// Event loop task closing
		}

	}

}
ClientTask task = new ClientTask();
task.start(); // start event task
task.join(); // waiting task stopped.
```

How to
------
1. First, make a subclass of EvTask.
2. Override OnMsgProc()
3. In EVM_INIT msg case, implement your codes and make instances of EdEvent objects.
4. In EVM_CLOSEmsg case, implement closing process(ex, releasing resources)
5. start task.(call start() method of EvTask)


