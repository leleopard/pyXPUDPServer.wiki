pyxpudpserver.XPlaneUDPServer.XPlaneUDPServer Class Reference

Inherits Thread.
# Public Member Functions
def __init__ (self)
constructor 
def initialiseUDP (self, Address, XPAddress, XPComputerName)
Initialise the UDP sockets to communicate with XPlane. 
def initialiseUDPXMLConfig (self, XMLConfigFile)
Initialise the UDP sockets to communicate with XPlane. 
def enableRedirectUDPtoXP (self, myAddress, XPAddress)
Enables the redirection of traffic received by the class to XPlane. 
def disableRedirectUDPtoXP (self)
Disables the redirection of traffic received by the class to XPlane. 
def enableForwardXPpackets (self, forwardAddresses)
Enables the forwarding of data received from XPLane to a list of IP addresses. 
def getData (self, dataReference)
Returns data last received from XPlane for the key, index provided. 
def printData (self, dataReference)
Prints data to the console for the key, index provided. 
def requestXPDref (self, dataref)
Request Dataref from XPlane - note calling getData('somedataref') will achieve the same effect and might be easier (will call this function in the background) 
def sendXPCmd (self, command, sendContinuous=False)
send command to XPlane 
def stopSendingXPCmd (self, command)
def sendXPDref (self, dataref)
send Dataref to XPlane 
def sendXPDref (self, dataref, index=0, value=0.0)
send Dataref to XPlane 
def registerXPCmdCallback (self, callback)
registers a callback function to be called if the class receives a sendXPCmd() call 
def run (self)
Internal thread loop - Do not call - use the start() method to start the thread, which will call run() infinite loop listening for data from XPlane. 
def restart (self, Address, XPAddress, XPComputerName)
restart the UDP sockets to communicate with XPlane 
def quit (self)
Call to stop the thread and close the UDP sockets. 