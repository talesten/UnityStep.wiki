1.首先需要对应C#和C++类型,参考[C#与C/C++的交互](http://www.cnblogs.com/warensoft/archive/2011/12/09/warenosoft3d.html)和[C#与C++之间类型的对应](http://www.cnblogs.com/zjoch/p/5999335.html)   
2.
``` javascript
public delegate void ServerCallBack(int clientID, IntPtr msgData,ushort size);
    byte[] data = new byte[size];
    Marshal.Copy(strMsg, data, 0, size);
```