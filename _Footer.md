# [개인 프로젝트]
# [C#으로 구현한 게임서버 네트워크 라이브러리]

### 1. 특징
1. 장르 : 실시간 소켓서버를 사용하는 게임서버장르 (ex: MMORPG, MORPG 혹은 수집형의 실시간 pvp 콘텐츠 등)를 염두하고 구현 진행 중
2. 언어 : C# (.Net Core 8.0)<br>
3. 개발 도구 : visual studio 2022, SSMS (MSSQL)
4. 서버 구조 : 역할, 기능적으로 분산된 게임서버구조를 가정
5. 프로젝트 주소
    - https://github.com/alclsTit/MyGameServer (서버 라이브러리 프로젝트)
    - https://github.com/alclsTit/CSharp_Project (서버 기능 모듈화 프로젝트)
   
### 2. 서버 구조

![dummy_server_structure](https://github.com/user-attachments/assets/8a4b26e0-14d4-44d6-8688-832336664e46)

- `현재 위와 같은 예상구조에서 실시간 소켓서버로 활용될 네트워크 라이브러리를 구현 중입니다`
- `기존에 구현해둔 개인서버를 내부 로직 변경 및 추가 수정하고 있습니다`

1. `client`
   - 게임에 접속 및 플레이할 유저 

2. `login` 
   - 로그인 서버 (웹 서버 / c#을 활용한 rest api 서버로 구현 예정 중)
   - 외부 플랫폼 서버와 연결되어 외부에서 생성한 계정에 대한 정보 컨트롤 및 내부 DB로부터 로그인 정보를 가져와 로그인처리 진행
   - 특징
     - 인증된 로그인 정보에 대해서만 gate 서버로 전달. gate 서버는 인증된 유저에 대한 정보만 관리
      
3. `gate`
   - 중계 서버 (소켓 서버)
   - 유저 세션관리, 서버간 패킷 중계
   - 특징  
     - 패킷 송수신과 관련된 부분과 콘텐츠 부분을 분리해서 작업할 수 있다
     - 모든 게임서버에서 유저 세션정보를 가지고 있지 않아도되며 콘텐츠 단에서 네트워크 단에서 사용하는 유저 세션정보에 접근할 위험이 없다
     - 하나의 서버에서 유저 세션을 모두 관리하기 때문에 중복로그인과 같은 처리가 상대적으로 용이하다   
     - 클라이언트가 모든 서버에 붙어서 socket io 작업을 진행하지 않고 중계서버에서 진행하므로 콘텐츠 서버의 socket io 부하를 줄일 수 있다
     - 멀티 프로세스로 구동 예정

4. `lobby`
   - 로비 서버
   - 유저가 선택한 서버의 캐릭터에 대한 정보처리 및 인게임 진입 플로우 진행

5. `game`
   - 게임 서버
   - 인게임 메인 로직이 구동되는 서버
   - 특징
     - 인게임 메인 로직 구현 (ex: 전투, 아이템 사용, 몬스터, 필드 이벤트(수집 등))
     - 멀티 프로세스로 구동 예정     

6. `manager`
   - 데이터 매니징 서버
   - 여러 게임서버의 데이터를 한 곳에서 관리할 필요가 있는 콘텐츠들에 대한 데이터 매니징 진행
   - 특징
     - 기능적으로 분산된 manager 서버 구현 예정 (ex:보스 몬스터 출현 스케줄러, 거래소, 캐시샵, 채널관리, 외부 서버에 api 전달 등) 

7. `database` 
   - 데이터 베이스 (RDBMS 사용)
   - 중요도가 높은 비휘발성의 물리적 데이터 저장소로 사용
   - 특징 
     - 기능적으로 분산된 데이터베이스 구현 예정 (Login DB, Game DB ...)
     - 데이터가 집중되는 테이블이 있는 경우 (ex: 캐릭터, 인벤토리 등) key 컬럼에 대한 모듈러 연산을 통한 테이블 파티셔닝 진행 예정 

8. `redis`
   - 캐시 메모리 서버 (redis 사용)
   - 중요도가 낮거나 빈번하게 조회가 필요한 휘발성 데이터 저장소, 캐시 메모리로서 사용 


### 4. 서버 세부사항

1. SocketBase
    - 정의
      - `Raw Socket을 포함한 Socket Wrapper 추상클래스. Socket을 이용한 작업 진행`
    - 위치
      - `MyGameServer\ServerEngine\Network\SystemLib\SocketBase.cs`
    - 특징
      - 사용자 정의 TCP 및 UDP 클래스가 상속하는 socket 관련 기능이 포함된 베이스 클래스 
      - socket의 상태, 연결유무와 같은 공통기능과 관련된 로직을 포함한 멤버 메서드 존재
      - socket의 상태의 경우 receive / send 를 동시에 갖고 있을 수 있기 때문에 enum에 대한 [Flags] 애트리뷰트를 설정하여 관리
        ```c#
        public abstract class SocketBase
        {
            // [0 0 0 0] [0 0 0 0] ([close][send/recv])
            // Socket 상태가 동시에 2개이상일 수 있어 [Flags] 애트리뷰트 사용
            [Flags]
            public enum eSocketState : int
            {
                None = 0,
                Sending = 1,
                SendComplete = 2,
                Recving = 4,
                RecvComplete = 8,
                Closing = 16,
                CloseComplete = 32
            }

            public enum eConnectState : int
            {
                NotConnected = 0,
                Connected = 1
            }
           
            protected Socket? mRawSocket;
            private object mLockObject = new object();
            private int mState = (int)eSocketState.None;
            private volatile int mConnected = 0;

            #region property
            public Log.ILogger Logger { get; protected set; }
            public Socket? GetSocket => mRawSocket;
            public int GetState => Volatile.Read(ref mState);
            #endregion

            ...

            // socket 연결 상태 세팅
            public bool SetConnect(eConnectState flag)
            {
                if (eConnectState.NotConnected != flag && eConnectState.Connected != flag)
                    throw new ArgumentException("Invalid flag value", nameof(flag));

                Interlocked.Exchange(ref mConnected, (int)flag);
                
                return true;
            }

            // socket 연결유무 확인
            public bool IsConnected()
            {
                return (int)eConnectState.Connected == Interlocked.CompareExchange(ref mConnected, 
                                                                                (int)eConnectState.Connected, 
                                                                                (int)eConnectState.Connected);
            }

            // socket 상태 변경
            public void UpdateState(eSocketState state)
            {
                Interlocked.Exchange(ref mState, (int)state);
            }

            // socket 상태 제거
           public void RemoveState(eSocketState state)
            {
                // 원자적 Read 및 이후 스택변수인 state 값을 사용하여 비트연산 진행 (thread-safe)
                var old_state = Volatile.Read(ref mState);
                var new_state = old_state & ~(int)state;

                Interlocked.Exchange(ref mState, new_state);
            }
            ...
        }
        ``` 

2. TcpSocket
    - 정의
      - `SocketBase 클래스를 상속하고 있는 Tcp 전용 Socket 클래스`
    - 위치
      - `MyGameServer\ServerEngine\Network\SystemLib\TcpSocket.cs`   
    - 특징
      - TcpSocket 전용 메서드 존재
      - Tcp protocol Socket과 관련된 `Socket 옵션 세팅`
        - Recv / Send 버퍼 사이즈 세팅, Recv / Send 타임아웃 세팅
        - Tcp protocol Socket의 소켓 단 heartbeat 옵션 세팅

3. ServerModule
    - 정의 
      - `실제 구동되는 서버들의 몸통 부분. 서버 모듈 클래스`
    - 위치
      - `MyGameServer\ServerEngine\Network\Server\ServerModule.cs`
    - 특징
      - 서버 프로세스가 띄워진 ip_address, port 정보 관리
      - 해당 서버에 연결된 서버들에 대한 `Listen 정보 관리`
      - 해당 서버에서 다른 클라이언트, 서버의 연결을 받기위한 `Acceptor 정보 관리`
      - 해당 서버에서 다른 서버의 연결을 받기 위한 `Connector 정보 관리`
      - `각종 풀링 정보 관리`
        - 해당 서버에 연결된 UserToken Pool 관리
        - 해당 서버에 연결된 UserToken 들에 대한 send/recv SocketAsyncEventArgs Pool 관리
        - 해당 서버에 연결된 UserToken 들에 대한 send/recv packet stream Pool 관리
      - 해당 서버에 연결된 ClientUserToken에 대한 uid 제공을 위한 UidGenerator 관리
      - `Socket Connected 이후의 UserToken 생성 및 receive 플로우 진행` 
      - 기타 정보
        - 서버 모듈 이름 (ex: game, indun, game_manager, world_manager...)
        - 서버 상태 (ex: initialized, SetupFinished, Running...)
        - 로거 
        - config

        ![server_module](https://github.com/user-attachments/assets/487793d3-ec7c-45d1-9a11-337cc28e888a)

4. NetworkSystemBase
    - 정의
      - `Acceptor, Connector의 공통 기능을 포함한 베이스 클래스`
    - 위치
      - `MyGameServer\ServerEngine\Network\SystemLib\NetworkSystemBase.cs`
    - 특징
      - `Acceptor 및 Connector 가 공통으로 갖고 있거나 사용할 멤버나 메서드를 포함한 추상 클래스`
        - Acceptor 및 Connector의 상태 관리
        - 자신의 자식 클래스인 Acceptor 혹은 Connector가 속한 `ServerModule 객체 관리`
        - Logger 관리
      - Initialize, Start, Stop 추상 메서드 존재 및 자식 클래스에서 이를 구현하도록 설정 

5. TcpAcceptor
    - 정의
     - `Tcp 통신을 위한 Accept 기능을 가진 클래스` 
    - 위치
      - `MyGameServer\ServerEngine\Network\SystemLib\TcpAcceptor.cs`
    - 특징
      - 별도의 Thread를 할당하여 해당 Thread에서 단독으로 루프를 통한 Accept 진행
        - 다수의 client의 접속요청을 주기적으로 받는 io 작업을 진행해야되기 때문에 별도의 Thread를 할당  
      - TcpAccetor 객체 생성시 Listen Socket은 한개가 생성되도록 작업
        - TcpAcceptor가 속한 ServerModule에서 여러개의 Acceptor가 필요한 경우 (ex: 하나의 서버에 다수의 다른 서버가 연결이 필요한 경우. 즉, game_manager 서버에 game 서버 여러대가 연결되는 경우 TcpAcceptor를 다수 생성)
      - socket을 통한 비동기 accept 진행시 사용할 비동기 이벤트 객체 SocketAsyncEventArgs의 경우 풀링하여 객체를 꺼내와서 사용
        - 풀링을 통한 빈번한 객체생성을 회피하여 객체 생성비용 최소화 및 미리 생성해둔 객체들에 대한 재활용
            ```c#
            public class TcpAcceptor : NetworkSystemBase
            {
                ...
                private TcpSocket? mListenSocket;

                private DisposableObjectPool<SocketAsyncEventArgs>? mAcceptEventArgsPool;

                private Thread mAcceptThread;
                private AutoResetEvent mThreadBlockEvent = new AutoResetEvent(true);
                private int mAcceptCount = 0;
                ...
            }

            public override bool Initialize(IConfigListen config_listen, IConfigEtc config_etc)
            {
                ...
                mListenSocket = new TcpSocket(CreateListenSocket(), base.Logger);

                var pool_default_size = m_config_etc.pools.list.FirstOrDefault(e => e.name.ToLower().Trim() == Name.ToLower().Trim())?.default_size;
                int maximum_retained = true == pool_default_size.HasValue ? pool_default_size.Value : m_config_listen.max_connection;

                mAcceptEventArgsPool = new DisposableObjectPool<SocketAsyncEventArgs>(
                    new SocketEventArgsObjectPoolPolicy(OnAcceptCompleteHandler), 
                    maximum_retained);

                UpdateState(eNetworkSystemState.Initialized);
                ...
            }

            public override bool Start()
            {
                ...

                UpdateState(eNetworkSystemState.Running);

                mAcceptThread.Start();

                ...

                return true;
            }

            ```
        - 풀링 사이즈는 해당 서버에서 수용가능한 MAX_CONNECTION로 지정하며 해당 수치를 초과한 accept 시도에 대해서는 현재 연결된 accept 대상들 중 disconnect되어 여유가 생길 때까지 대기하도록 작업 진행   
            ```c#
            while (mState == (int)eNetworkSystemState.Running)
            {
                while (true == CheckMaxConnection())
                {
                    // accept된 객체의 수가 현재 max_connection을 초과하게 되는 경우
                    // 기존 connection이 disconnect 될 때까지 추가 connect를 받지 않고 대기
                    Thread.Sleep(100);
                }

                mThreadBlockEvent.WaitOne();

                SocketAsyncEventArgs? accept_event_args = null;
                try
                {
                    accept_event_args = mAcceptEventArgsPool.Get();

                    var pending = mListenSocket?.GetSocket?.AcceptAsync(accept_event_args);
                    if (false == pending)
                        OnAcceptCompleteHandler(null, accept_event_args);
                }
                catch (Exception ex)
                {
                    Logger.Error($"Exception in TcpAcceptor.StartAccept() - {ex.Message} - {ex.StackTrace}", ex);
                    if (null != accept_event_args)
                        mAcceptEventArgsPool.Return(accept_event_args);
                    mListenSocket?.DisconnectSocket();
                }
            }
            ```
        - 한번에 하나의 접속을 Thread-Safe하게 처리하기 위해서 AutoResetEvent 사용
        - Connect - Accept 완료시 ServerModule 클래스에 정의된 UserToken 생성 및 Receive / Send 플로우 진행 및 Accept 관련 SocketAsyncEventArgs Pool에 다쓴 객체 초기화 후 반환 
            ```c#
            public void OnAcceptCompleteHandler(object? sender, SocketAsyncEventArgs e)
            {
                bool completed = false;
                try
                {
                    ...

                    // connection 완료시 UserToken 생성 및 해당 token에 대한 receive / send 로직 처리 진행
                    ServerModule.OnNewClientCreateHandler(e, false);

                    mThreadBlockEvent.Set();

                    if (Logger.IsEnableDebug)
                        Logger.Debug($"TcpAcceptor Accept Complete");

                    completed = true;
                }
                catch (Exception ex)
                {
                    completed = false;
                    Logger.Error($"Exception in TcpAcceptor.OnAcceptCompleteHandler() - {ex.Message} - {ex.StackTrace}");
                }
                finally
                {
                    // 사용된 객체 반환 
                    mAcceptEventArgsPool?.Return(e);

                       if (completed)
                            Interlocked.Increment(ref mAcceptCount);
                }
            }
            ``` 

6. TcpConnector
    1. 정의
        - `클라이언트 혹은 서버가 서버에 연결을 요청하기 위해 사용하는 Connector 클래스`
    2. 위치
        - `MyGameServer\ServerEngine\Network\SystemLib\TcpConnector.cs`
    3. 특징
        - TcpSocket 생성 및 별도의 Pool을 생성하지 않고 비동기 connect 진행시 사용할 SocketAsyncEventArgs 비동기 이벤트 객체 생성 후 입력 파라미터로 전달된 접속할 대상의 ip address, port에 대한 EndPoint 세팅 후 연결 시도 진행           
            ```c#
            public override bool Start(string address, ushort port, bool client_connect = true)
            {
                ...

                try
                {
                    ...

                    ConnectEventArgs = new SocketAsyncEventArgs();
                    ConnectEventArgs.Completed += new EventHandler<SocketAsyncEventArgs>(OnConnectCompleteHandler);
                    ConnectEventArgs.RemoteEndPoint = new IPEndPoint(IPAddress.Parse(address), port);
                    ConnectEventArgs.UserToken = true == client_connect ? new ClientUserToken() : new ServerUserToken();

                    var pending = mClientSocket.GetSocket?.ConnectAsync(ConnectEventArgs);
                    if (false == pending)
                        OnConnectCompleteHandler(null, ConnectEventArgs);

                    UpdateState(eNetworkSystemState.Running);

                    ...

                    return true;
                }
                catch (Exception ex)
                {
                    Logger.Error($"Exception in TcpConnector.StartConnect() - {ex.Message} - {ex.StackTrace}", ex);
                    return false;
                }
            }
            ``` 
        - Connect - Accept 완료시 ServerModule 클래스에 정의된 UserToken 생성 및 Receive / Send 플로우 진행
            ```c#
            public void OnConnectCompleteHandler(object? sender, SocketAsyncEventArgs e)
            {
                ...
                
                try
                {
                    Interlocked.Exchange(ref mRemoteEndpoint, (IPEndPoint?)e.RemoteEndPoint);
                    if (null == mRemoteEndpoint)
                        Logger.Error($"Error in TcpConnector.OnConnectCompleteHandler() - RemoteEndPoint is null");

                    // connection 완료시 UserToken 생성 및 해당 token에 대한 receive / send 로직 처리 진행
                    ServerModule.OnNewClientCreateHandler(e, true);

                    if (Logger.IsEnableDebug)
                        Logger.Debug($"Debug in TcpConnector.OnConnectCompleteHandler() - [{Name}][{mRemoteEndpoint?.Address}:{mRemoteEndpoint?.Port}] Server join Complete");
                }
                catch (Exception ex)
                {
                    Logger.Error($"Exception in TcpConnector.OnConnectCompleteHandler() - {ex.Message} - {ex.StackTrace}", ex);
                    return;
                }
            }
            ``` 
7. UserToken 
    1. 정의
        - `Connection 완료 후 생성되는 Client / Server의 연결정보를 갖고 있는 UserToken 추상 클래스`
    2. 위치
        - `MyGameServer\ServerEngine\Network\ServerSession\UserToken.cs`    
    3. 특징
        - Socket을 통해서 실제로 연결된 대상과 `데이터를 송수신하는데 사용되는 유저객체`
          - Socket 통신용 (recv / send) 비동기 이벤트 객체 SocketAsyncEventArgs을 가지고 있으며 외부 Pool 객체로부터 가져온 해당 객체들을 사용하여 비동기 recv 및 send 진행  
        - 별도의 `sending queue를 가지고` 있으며 불특정 다수의 스레드에서 추가된 `직렬화된 패킷 데이터를 큐잉`  
        - `별도의 스레드`에서 현재 존재하는 UserToken 객체를 순회하며 `SendAsyncEventArgs의 BuffList에 sending queue로부터 추가된 각각의 Buffer를 추가하여 클라이언트에 패킷 데이터를 모아서 보낸다`
            - 패킷 추가 스레드와 처리 스레드를 분리하여 부하분산 및 패킷 처리속도를 증가시킬 수 있다
            - 패킷을 일정부분 모아서 보내기 때문에 비동기 IO 빈도수를 상대적으로 줄일 수 있다
        - send 메서드에서 전달받은 패킷이 내부로직 문제로 정상적으로 전송되지 않았을 경우 혹은 한번에 `패킷 데이터가 모두 전송되지 않았을 경우를 대비하여 백업용 sending queue를 추가하여 이를 활용하여 잔여 데이터송신 진행`
            - sending queue로 사용하는 Channel의 특성상 Channel.Writer.Complete 이후 새로운 Channel이 생성될 때까지 전달되는 패킷은 백업용 sending queue에 추가.
            send 메서드 진행시, 백업큐를 선제적으로 확인하고 데이터가 있을 경우 기존 sending queue에 데이터를 추가하여 한꺼번에 데이터송신 진행  
            - send 작업을 완료하였을 때, 전송된 바이트 수(byteTransferred)보다 SocketAsyncEventArgs 비동기 객체의 BufferList에 존재하는 Buffer의 크기의 합이 더 큰 경우, 
              해당 send 작업을 통해 모든 데이터가 전송되지 않은 상태이므로 남아있는 데이터를 버퍼에 담아 재전송 진행  
        - TcpSocket 단에서 heartbeat를 통해서 네트워크 상에서의 단절을 위해 하트비트를 체크하는 것 이외에 session 단에서도 클라이언트와 서버간 주기적인 heartbeat 패킷 송수신을 통해 socket에 연결된 클라이언트가 비정상 상태인지 아닌지 구분하기 위하여 `heartbeat 기능을 추가` 
         
        ![user_token](https://github.com/user-attachments/assets/71ca3520-1269-4fd4-a376-c445b6ced597)

        ```c#
        public abstract class UserToken : IDisposable
        {
            ...
            
            private IPEndPoint? mLocalEndPoint;
            private IPEndPoint? mRemoteEndPoint;
            // send backup queue
            private ConcurrentQueue<SendStream> mSendBackupQueue = new ConcurrentQueue<SendStream>();   
            // send queue
            protected Channel<SendStream>? SendQueue { get; private set; }
            // recv handler
            public RecvMessageHandler? RecvMessageHandler { get; private set; }   
            // packet parser
            public ProtoParser mProtoParser { get; private set; } = new ProtoParser();

            // heartbeat timer
            private System.Threading.Timer? mBackgroundTimer = null;
            private volatile int mHeartbeatCheckTime;
            private volatile int mLastHeartbeatCheckTime;
            private volatile int mHeartbeatCount;
            
            // user uid
            public string mTokenId { get; protected set; } = string.Empty;
            // socket 
            public SocketBase Socket { get; protected set; }
            public SocketAsyncEventArgs? SendAsyncEvent { get; private set; }           
            public SocketAsyncEventArgs? RecvAsyncEvent { get; private set; }  
            // send에 사용되는 buffer를 담고있는 stream 객체풀
            public SendStreamPool? SendStreamPool { get; private set; }         
            ...

            protected bool InitializeBase(Log.ILogger logger, IConfigNetwork config_network, SocketBase socket, 
                                      SocketAsyncEventArgs send_event_args, SocketAsyncEventArgs recv_event_args, 
                                      SendStreamPool send_stream_pool, RecvStream recv_stream, 
                                      Func<SocketAsyncEventArgs?, SocketAsyncEventArgs?, SendStreamPool?, bool> retrieve_event)
            {
                ...

                SendAsyncEvent = send_event_args;
                RecvAsyncEvent = recv_event_args;

                // sending queue에 큐 최대사이즈를 지정하여 생성
                SendQueue = Channel.CreateBounded<SendStream>(capacity: config_network.config_socket.send_queue_size);

                RecvMessageHandler = new RecvMessageHandler(stream: recv_stream, max_buffer_size: config_network.config_socket.recv_buff_size, logger: logger);

                // UseToken 생성 후 heartbeat_start_time(sec) 이후 heartbeat check 진행
                mBackgroundTimer = new Timer(HeartbeatCheck, null,
                              TimeSpan.FromSeconds(config_network.config_socket.heartbeat_start_time),
                              TimeSpan.FromSeconds(config_network.config_socket.heartbeat_check_time));

                return true;
            }

            // ThreadPool에서 가져온 임의의 작업자 스레드(백그라운드 스레드)에서 실행
            // 자식 클래스에서 오버라이딩하여 사용할 수도 있으므로 일단 가상함수로 선언
            public virtual void HeartbeatCheck(object? state)
            {
                try
                {
                    ...

                    if (0 != Interlocked.CompareExchange(ref mHeartbeatCheckTime, 0, 0))
                    {
                        // 클라이언트로부터 heartbeat 패킷이 서버로 전달되었고
                        // heartbeat interval이 지나서 체크되어야할 시간일 때.
                        if (mLastHeartbeatCheckTime == Interlocked.CompareExchange(ref mHeartbeatCheckTime, mHeartbeatCheckTime, mLastHeartbeatCheckTime))
                        {
                            // 하트비트 시간이 갱신이 안되었다. 즉, 클라이언트로부터 하트비트 패킷이 제대로 전달이 되지 않았다
                            int increased = Interlocked.Increment(ref mHeartbeatCount);
                            if (null != mConfigSocket && increased >= mConfigSocket.heartbeat_count)
                            {
                                // disconnect session
                                ProcessClose(true);

                                ...
                            }
                        }
                        else
                        {
                            Interlocked.Exchange(ref mHeartbeatCount, 0);
                        }
                    }
                }
                catch (Exception)
                {
                    throw;
                }
            }

            // 클라이언트 or 서버로부터 전달받은 heartbeat 패킷 시간
            public void SetHeartbeatCheckTime(int time)
            {
                if (0 != Interlocked.CompareExchange(ref mHeartbeatCheckTime, 0, 0))
                    Interlocked.Exchange(ref mLastHeartbeatCheckTime, mHeartbeatCheckTime);

                Interlocked.Exchange(ref mHeartbeatCheckTime, time);
            }

            // protobuf 형식의 메시지를 받아 직렬화한 뒤 비동기로 메시지 큐잉
            public virtual async ValueTask SendAsync<TMessage>(TMessage message, ushort message_id, CancellationToken canel_token)  where TMessage : IMessage
            {
                ...

                bool result = false;
                SendStream stream = SendStreamPool.Get();
                try
                {
                    if (mProtoParser.TrySerialize(message: message,
                                                message_id: message_id,        
                                                stream: stream))
                    {
                        // I/O 작업으로 인해 대기시간이 길게 발생할 수 있어 반환타입으로 ValueTask -> Task로 수정
                        result = await StartSendAsync(stream: stream, cancel_token: canel_token);
                    }
                    else
                    {
                        Logger.Error($"Error in UserToken.SendAsync() - Fail to Serialize");
                    }
                }
                catch (Exception ex)
                {
                    Logger.Error($"Exception in UserToken.SendAsync() - {ex.Message} - {ex.StackTrace}");
                }
                finally
                {
                    if (!result) SendStreamPool.Return(stream);
                }
            }

             // protobuf 형식의 메시지를 받아 직렬화한 뒤 동기로 메시지 큐잉
            public virtual bool Send<TMessage>(TMessage message, ushort message_id)
                where TMessage : IMessage
            {
                ...

                bool result = false;
                SendStream stream = SendStreamPool.Get();
                try
                {
                    if (mProtoParser.TrySerialize(message: message,
                                                message_id: message_id,
                                                stream: stream))
                    {
                        result = StartSend(stream);
                    }
                    else
                    {
                        Logger.Error($"Error in UserToken.Send() - Fail to Serialize");
                    }
                }
                catch (Exception ex)
                {
                    Logger.Error($"Exception in UserToken.Send() - {ex.Message} - {ex.StackTrace}");
                }
                finally
                {
                    if (!result) SendStreamPool.Return(stream);
                }

                return result;
            }

            private async Task InternalSendAsync(SendStream stream, CancellationToken cancel_token)
            {
                try
                {
                    if (null == SendQueue) 
                        throw new NullReferenceException(nameof(SendQueue));

                    await SendQueue.Writer.WriteAsync(item: stream, cancellationToken: cancel_token);
                }
                catch (Exception ex)
                {
                    Logger.Warn($"Warning in UserToken.InternalSendAsync() - Fail to Channel.Writer.WriteAsync(). exception = {ex.Message}." +
                                $"SendStream = {Newtonsoft.Json.JsonConvert.SerializeObject(stream, Newtonsoft.Json.Formatting.Indented)}. stack_trace = {ex.StackTrace}");

                    // 쓰기에 실패하면 백업 큐에 다시 저장
                    // Todo: 지속적으로 실패하여 백업 큐에 저장되는 대상에 대한 retry 처리 필요
                    mSendBackupQueue.Enqueue(item: stream);
                }
            }

            // 여러 스레드에서 호출. 패킷 send 진행 시 큐에 비동기로 데이터 추가
            public async Task<bool> StartSendAsync(ArraySegment<byte> buffer, CancellationToken cancel_token)
            {
                ...

                Socket.UpdateState(SocketBase.eSocketState.Sending);

                // mCompleteFlag = false 일 때만 queue에 데이터 추가
                if (0 == Interlocked.CompareExchange(ref mCompleteFlag, 0, 0))
                { 
                    // 백업 큐에 데이터가 있는지 확인하고 송신 큐에 해당 데이터를 추가
                    while (!mSendBackupQueue.IsEmpty) 
                    {
                        if (mSendBackupQueue.TryDequeue(out var backup_stream))
                            await InternalSendAsync(stream: backup_stream, cancel_token: cancel_token);
                    }

                    // 일반적인 데이터 송신을 위한 송신 큐에 데이터 추가
                    await InternalSendAsync(stream: stream, cancel_token: cancel_token);
                }
                else
                {
                    // Channl이 아직 생성되지 않은 경우 백업 큐에 데이터를 보관 
                    mSendBackupQueue.Enqueue(stream);
                }

                return true;
            }

            private void InternalSend(SendStream stream)
            {
                bool internal_result = false;
                try
                {
                    if (null == SendQueue)
                        throw new NullReferenceException(nameof(SendQueue));

                    internal_result = SendQueue.Writer.TryWrite(item: stream);
                }
                catch (Exception ex)
                {
                    Logger.Warn($"Warning in UserToken.InternalSend() - Fail to Channel.Writer.TryWrite(). exception = {ex.Message}." +
                                $"SendStream = {Newtonsoft.Json.JsonConvert.SerializeObject(stream, Newtonsoft.Json.Formatting.Indented)}. stack_trace = {ex.StackTrace}");
                }
                finally
                {
                    // Todo: 지속적으로 실패하여 백업 큐에 저장되는 대상에 대한 retry 처리 필요
                    if (!internal_result) mSendBackupQueue.Enqueue(item: stream);
                }
            }

            // 여러 스레드에서 호출. 패킷 send 진행 시 큐에 동기로 데이터 추가
            public bool StartSend(SendStream stream)
            {
                ...

                Socket.UpdateState(SocketBase.eSocketState.Sending);

                // mCompleteFlag = false 일 때만 queue에 데이터 추가
                if (0 == Interlocked.CompareExchange(ref mCompleteFlag, 0, 0))
                {
                    // 백업 큐에 데이터가 있는지 확인하고 송신 큐에 해당 데이터를 추가
                    while (!mSendBackupQueue.IsEmpty)
                    {
                        if (mSendBackupQueue.TryDequeue(out var backup_stream))
                            InternalSend(backup_stream);
                    }

                    // 일반적인 데이터 송신을 위한 송신 큐에 데이터 추가
                    InternalSend(stream);
                }
                else
                {
                    mSendBackupQueue.Enqueue(stream);
                }
                
                return true;
            }

            // 별도의 패킷 처리 스레드에서 호출. 큐잉된 패킷 데이터들에 대한 실질적인 비동기 send 진행
            // io_thread가 5개일 경우 5개의 스레드에서 각 호출
            public virtual async ValueTask ProcessSendAsync()
            {
                if (!Connected || null == SendQueue || null == SendAsyncEvent)
                    return;

                // 해당 메서드가 호출되는 순간 Channel.Writer를 Complete로 변경. 더 이상 queue에 데이터 추가가 안됨
                if (0 == Interlocked.CompareExchange(ref mCompleteFlag, 1, 0))
                {
                    try
                    {
                        // Channel 닫기
                        SendQueue.Writer.Complete();

                        await foreach(var item in SendQueue.Reader.ReadAllAsync())
                            SendAsyncEvent.BufferList?.Add(item.Buffer);
                    }
                    catch (Exception ex)
                    {
                        Logger.Error($"Exception in UserToken.ProcessSendAsync() - {ex.Message} - {ex.StackTrace}");
                    }
                    finally
                    {
                        //channel의 complete 호출시 해당 channel을 재사용하는것이 아닌 새로운 channel을 생성하여 이후로직을 처리
                        if (null != mConfigSocket)
                            SendQueue = Channel.CreateBounded<SendStream>(capacity: mConfigSocket.send_buff_size);
                        else
                            SendQueue = Channel.CreateBounded<SendStream>(capacity: Utility.MAX_SEND_BUFFER_SIZE_COMMON);

                        // mCompleteFlag = false로 변경하여 송신 큐에 데이터를 담을 수 있도록 변경
                        Interlocked.Exchange(ref mCompleteFlag, 0);         
                    }
                }

                // 비동기 송신
                try
                {
                    var pending = Socket.GetSocket?.SendAsync(SendAsyncEvent);
                    if (false == pending)
                        OnSendCompleteHandler(null, SendAsyncEvent);
                }
                catch (Exception ex)
                {
                    Logger.Error($"Exception in UserToken.ProcessSendAsync() - {ex.Message} - {ex.StackTrace}");
                }
            }

            // send callback handler
            public virtual void OnSendCompleteHandler(object? sender, SocketAsyncEventArgs e)
            {
                try
                {
                    var socket_error = e.SocketError;
                    var bytes_transferred = e.BytesTransferred;

                    if (false == AsyncCallbackChecker.CheckCallbackHandler(socket_error, bytes_transferred))
                    {
                        Logger.Error($"Error in UserToken.OnSendCompleteHandler() - SocketError = {socket_error}, BytesTransferred = {bytes_transferred}");
                        return;
                    }

                    // 네트워크 상태이상으로 한번에 보내지지 못한 미처리패킷에 대한 후처리 진행
                    if (null != e.BufferList)
                    {
                        // e.BytesTransferred(실제 전송한 바이트 수)가 BufferList의 각 사이즈 합계(버퍼리스트 총 바이트 수)보다 작다면 재전송
                        int buffer_bytes_transferred = e.BufferList.Sum(buffer => buffer.Count);

                        if (bytes_transferred < buffer_bytes_transferred)
                        {
                            Logger.Warn($"Warning in UserToken.OnSendCompleteHandler() - Partial send detected. Transferred {bytes_transferred} bytes, expected {buffer_bytes_transferred}");

                            List<ArraySegment<byte>> remaining_buffers = GetRemainingBuffers(buffer_list: e.BufferList, bytesTransferred: bytes_transferred);

                            e.BufferList = remaining_buffers;

                            var pending = Socket.GetSocket?.SendAsync(e);
                            if (false == pending)
                                OnSendCompleteHandler(sender, e);
                        }
                        else
                        {
                            // 모든 데이터가 정상적으로 전달
                            if (Logger.IsEnableDebug)
                                Logger.Debug($"All data sent successfully. Transferred {bytes_transferred} bytes. expected {buffer_bytes_transferred}");
                        }
                    }
                    else
                    {
                        Logger.Error($"Error in UserToken.OnSendCompleteHandler() - Send BufferList is Empty. e.BufferList is null");
                    }
                }
                catch (Exception ex) 
                {
                    Logger.Error($"Exception in UserToken.OnSendCompleteHandler() - {ex.Message} - {ex.StackTrace}", ex);
                }
            }
        }

        public class ClientUserTokenManager : UserTokenManager
        {
            private ConcurrentDictionary<int, List<ClientUserToken>> mThreadUserTokens = new ConcurrentDictionary<int, List<ClientUserToken>>();

            public ConcurrentDictionary<string, ClientUserToken> UserTokens { get; private set; } = new ConcurrentDictionary<string, ClientUserToken>();

            ...

            public bool Initialize(int max_connection)
            {
                if (0 >= max_connection)
                    throw new ArgumentNullException(nameof(max_connection));

                try
                {
                    int max_send_thread_count = m_config_network.max_send_thread_count;
                    int user_per_thread = max_connection / max_send_thread_count;
                    for (var i = 0; i < max_send_thread_count; ++i)
                        mThreadUserTokens.TryAdd(i, new List<ClientUserToken>(user_per_thread));

                    return true;
                }
                catch (Exception ex)
                {
                    Logger.Error($"Exception in ClientUserTokenManager.Initialize() - {ex.Message} - {ex.StackTrace}", ex);
                    return false;
                }
            }

            public bool TryAddUserToken(string uid, ClientUserToken token)
            {
                if (string.IsNullOrEmpty(uid))
                    throw new ArgumentException(nameof(uid));

                if (null == token)
                    throw new ArgumentNullException(nameof(token));

                if (false == int.TryParse(uid[0].ToString(), out var uid_first_index))
                    throw new ArgumentNullException(nameof(uid));

                // uid의 일의 자리 값을 꺼낸다
                // ex: max_send_thread_count가 4라면, 1 >> 1, 5 >> 1, 9 >> 1 
                int index = uid_first_index % m_config_network.max_send_thread_count;
                mThreadUserTokens[index].Add(token);

                return UserTokens.TryAdd(uid, token);
            }

            public bool TryRemoveToken(string uid)
            {
                if (UserTokens.TryGetValue(uid, out var token))
                {
                    token.Dispose();

                    return true;
                }

                return false;
            }

            public async ValueTask Run(int index)
            {
                if (0 > index || base.m_config_network.max_io_thread_count <= index)
                    throw new ArgumentException($"Index {index}");

                while (true)
                {
                    foreach (var token in mThreadUserTokens[index])
                    {
                        await token.ProcessSendAsync();
                    }

                    Thread.Sleep(10);
                }
            }

            ...
        }

        ```
        - Socket Connection 완료시 UserToken의 StartReceive 메서드를 통해서 packet receive 진행. ServerModule로부터 할당받은 RecvStream의 buffer를 사용하여 RecvAsyncEvent (recv용 SocketAsyncEventArgs 객체)의 buffer를 세팅하고 비동기 recv 작업 진행 
            - 기존 RecvStream의 buffer에 전달받은 패킷 데이터를 offset부터 패킷 사이즈만큼 할당하여 이를 참조하는 ArraySegment<byte>를 할당받아 직렬화된 패킷을 역직렬화하여 재조립
            - 재조립된 패킷의 type에 맞는 callback handler를 실행하여 패킷 데이터를 이용한 로직처리 진행
            - 이후의 패킷을 계속 수신하기 위헤서 receive 함수인 StartReceive를 실행
              
        ```c#
        public virtual void StartReceive()
        {
            ...

            Socket.UpdateState(SocketBase.eSocketState.Recving);

            try
            {
                // RecvStream 객체를 가져온뒤 미리할당해둔 버퍼를 RecvAsyncEvent에 세팅
                var buffer = RecvMessageHandler?.GetBuffer;
                if (buffer.HasValue)
                {
                    RecvAsyncEvent.SetBuffer(buffer: buffer.Value.Array, offset: buffer.Value.Offset, count: buffer.Value.Count);
                    var pending = Socket.GetSocket?.ReceiveAsync(e: RecvAsyncEvent);
                    if (false == pending)
                        OnRecvCompleteHandler(null, e: RecvAsyncEvent);
                }
                else
                {
                    Logger.Error($"Error in UserToken.StartReceive() - Buffer Set Error");
                    ProcessClose();
                    return;
                }
            }
            catch (Exception ex)
            {
                Logger.Error($"Exception in UserToken.StartReceive() - {ex.Message} - {ex.StackTrace}");
                ProcessClose();
                return;
            }
        }

        // recv callback handler
        public virtual void OnRecvCompleteHandler(object? sender, SocketAsyncEventArgs e)
        {
            var socket_error = e.SocketError;
            var bytes_transferred = e.BytesTransferred;

            if (false == AsyncCallbackChecker.CheckCallbackHandler(socket_error, bytes_transferred))
            {
                Logger.Error($"Error in UserToken.OnRecvCompleteHandler() - SocketError = {socket_error}, BytesTransferred = {bytes_transferred}");
                return;
            }

            if (null == RecvMessageHandler)
            {
                Logger.Error($"Error in UserToken.OnRecvCompleteHandler() - RecvMessageHandler is null");
                return;
            }

            Socket.RemoveState(SocketBase.eSocketState.Recving);

            try
            {
                if (false == RecvMessageHandler.WriteMessage(bytes_transferred))
                {
                    Logger.Error($"Error in UserToken.OnRecvCompleteHandler() - Buffer Write Error");
                    return;
                }

                ArraySegment<byte> recv_buffer;
                var read_result = RecvMessageHandler.TryGetReadBuffer(out recv_buffer);
                if (false == read_result && null != mConfigNetwork)
                {
                    int max_recv_buffer = mConfigNetwork.config_socket.recv_buff_size;
                    RecvMessageHandler.ResetBuffer(new RecvStream(buffer_size: max_recv_buffer), max_recv_buffer);

                    RecvMessageHandler.TryGetReadBuffer(out recv_buffer);

                    Logger.Warn($"Warning in UserToken.OnRecvCompleteHandler() - RecvStream is created by new allocator");
                }

                var process_length = RecvMessageHandler?.ProcessReceive(recv_buffer);
                if (false == process_length.HasValue || 
                    0 > process_length || RecvMessageHandler?.GetHaveToReadSize < process_length)
                {
                    Logger.Error($"Error in UserToken.OnRecvCompleteHandler() - Buffer Processing Error. Read bytes = {process_length}");
                    return; 
                }


                if (false == RecvMessageHandler?.ReadMessage(process_length.Value))
                {
                    Logger.Error($"Error in UserToken.OnRecvCompleteHandler() - Buffer Read Error");
                    return;
                }

                StartReceive();

            }
            catch (Exception ex)
            {
                Logger.Error($"Exception in UserToken.OnRecvCompleteHandler() - {ex.Message} - {ex.StackTrace}");
                return;
            }
        }

        ```

8. ClientUserToken
    1. 정의
        - `Client와의 Connection 완료 시 생성되는 Client의 UserToken 객체`
    2. 위치
        - `MyGameServer\ServerEngine\Network\ServerSession\ClientUserToken.cs`     
    3. 특징
        - 클라이언트단에 속해있는 UserToken의 정보관리 
          - 연결된 클라이언트 ip address, port 등
        - 클라이언트와 Connection 이후 생성된 Socket을 사용하여 recv / send 진행  

9. ServerUserToken
    1. 정의
        - `Server와의 Connection 완료 시 생성되는 Server의 UserToken 객체`
    2. 위치
        - `MyGameServer\ServerEngine\Network\ServerSession\ServerUserToken.cs`
    3. 특징
        - 서버단에 속해있는 UserToken의 정보관리   
          - 연결된 서버의 ip address, port. 서버이름, 서버타입, 서버프로세스 아이디 등
        - 서버와 Connection 이후 생성된 Socket을 사용하여 recv / send 진행 

10. ProtoParser
    1. 정의
        - `패킷 직렬화 및 역직렬화 클래스 및 사용될 protobuf message`
    2. 위치
        - `MyGameServer\ServerEngine\Network\Message\PacketParser.cs`   
        - `MyGameServer\ServerEngine\Network\Protocol\Proto\client_message.proto 및 MyGameServer\ServerEngine\Network\Protocol\output\ClientMessage.cs`
        - `MyGameServer\ServerEngine\Network\Protocol\Proto\server_message.proto 및 MyGameServer\ServerEngine\Network\Protocol\output\ServerMessage.cs`
    3. 특징
        - Google.Protobuf를 사용한 직렬화 / 역직렬화 로직 구현 
          - 직렬화시 바이너리형태로 변환하여 인코딩되므로 텍스트 기반의 xml, json 형식의 데이터를 전달하는 것보다 빠르고 사이즈가 작다
          - IDL을 지원하기 때문에 언어 및 플랫폼이 다르더라도 데이터 통신이 가능하다
          - 작성 포맷 (service, message, enum)이 존재하기 때문에 협업 시 규격화된 패킷 포맷으로 작성할 수 있다 
        - 패킷 메시지는 헤더 + 바디로 구성
          - 패킷 헤더 : 패킷 사이즈 + 패킷 타입
          - 패킷 메시지 : Google.Protobuf로 작성한 message
        - 패킷 메시지 역직렬화시 내부에서 사용하는 Google.Protobuf.MessageParser에 대한 전역객체 처리
          - 전역객체로 관리함으로써 GC 호출에 의한 성능 저하 방지 및 메모리 효율화
        ```c#
        // proto 파일
        // ---------------------------------------------------------------------------------------------------------------- 
        syntax = "proto3";

        // c#언어에 한하여 구체적인 namespace 설정
        option csharp_namespace = "NetworkEngineMessage";

        // proto 파일 안에서 enum, message, service 이름의 충돌방지 논리적 namespace
        package ClientService;

        // cpe : client protocol enum
        // cpm : client protocol message

        enum message_id
        {
            none = 0;
            cpe_ping_pong_cs = 1;
            cpe_ping_pong_sc = 2;
            max = 65535;
        }

        message cpm_ping_pong_cs
        {
            string message = 1;
        }

        message cpm_ping_pong_sc
        {
            string message = 1;
        }
        
        // ---------------------------------------------------------------------------------------------------------------- 
        
        // 서버에서 사용하는 MessageParser 전역처리 
        //  - Deserialize 진행시 생성 및 파괴를 통한 과도한 GC 발생되는 것을 방지
        //  - 메모리 효율성
        public static class ProtoMessageParser
        {
            private enum eMessageType
            {
                Client = 0,
                Server = 1
            }

            private static bool m_initialized = false;
            private static readonly int m_client_index = (int)eMessageType.Client;
            private static readonly int m_server_index = (int)eMessageType.Server;

            // 0: client message
            // 1: server message
            private static readonly List<Dictionary<ushort, MessageParser>> m_parsers = new List<Dictionary<ushort, MessageParser>>()
            {
                new Dictionary<ushort, MessageParser>(),    // client parser
                new Dictionary<ushort, MessageParser>()     // server parser
            };

            public static MessageParser? GetClientParser(ushort message_id) => GetParser(m_client_index, message_id);
            public static MessageParser? GetServerParser(ushort message_id) => GetParser(m_server_index, message_id);

            public static void InitializeClientMessageParsers()
            {
                //AddClientMessageParser(message_id: message_id.CpePingPongCs);
                //AddClientMessageParser(message_id: message_id.CpePingPongSc);
            }

            public static void InitializeServerMessageParsers()
            {
                AddServerMessageParser(message_id: message_id.SpePingPongCs);
                AddServerMessageParser(message_id: message_id.SpePingPongSc);
            }

            public static void AddClientMessageParser<TMessage>(ushort message_id)
                where TMessage : IMessage<TMessage>, new()
            {
                m_parsers[m_client_index].Add(message_id, new MessageParser<TMessage>(() => new TMessage()));
            }

            public static void AddServerMessageParser<TMessage>(ushort message_id)
                where TMessage : IMessage<TMessage>, new()
            {
                m_parsers[m_server_index].Add(message_id, new MessageParser<TMessage>(() => new TMessage()));
            }

            private static MessageParser? GetParser(int index, ushort message_id)
            {
                return m_parsers[index].TryGetValue(message_id, out var parser) ? parser : null;
            }

            public static void SetInitializeFlag(bool flag)
            {
                m_initialized = flag;
            }

            public static bool GetInitializeFlag()
            {
                return m_initialized;
            }
        }

        public class ProtoParser
        {
            // serialize protobuf message
            //  - 전달받은 Stream 객체의 버퍼에 메시지 직렬화
            public ArraySegment<byte> Serialize<TMessage>(TMessage message, ushort message_id, SendStream stream) where TMessage : IMessage
            {

                if (null == message) 
                    throw new ArgumentNullException(nameof(message));

                if (message_id < 0 || message_id > Utility.MAX_PACKET_DEFINITION_SIZE) 
                    throw new ArgumentOutOfRangeException(nameof(message_id));

                if (null == stream.Buffer.Array)
                    throw new ArgumentNullException(nameof(stream.Buffer.Array));

                var header_size = Utility.MAX_PACKET_HEADER_SIZE + Utility.MAX_PACKET_HEADER_TYPE;
                var body_size = message.CalculateSize();
                var packet_size = header_size + body_size;
                int offset = 0;

                if (stream.Buffer.Array.Length < packet_size)
                    throw new InvalidOperationException("SendStream.Buffer is too small for the serialized packet");

                Buffer.BlockCopy(BitConverter.GetBytes(header_size), 0, stream.Buffer.Array, offset, Utility.MAX_PACKET_HEADER_SIZE);
                offset += Utility.MAX_PACKET_HEADER_SIZE;

                Buffer.BlockCopy(BitConverter.GetBytes(message_id), 0, stream.Buffer.Array, offset, Utility.MAX_PACKET_HEADER_TYPE);
                offset += Utility.MAX_PACKET_HEADER_TYPE;

                Buffer.BlockCopy(message.ToByteArray(), 0, stream.Buffer.Array, offset, body_size);

                return stream.Buffer;
            }

            // check and set. serialize protobuf message.
            //  - 전달받은 Stream 객체의 버퍼에 메시지 직렬화 및 결과 반환
            public bool TrySerialize<TMessage>(TMessage message, ushort message_id, SendStream stream, int offset = 0) where TMessage: IMessage
            {
                if (null == message)
                    throw new ArgumentNullException(nameof(message));

                if (message_id < 0 || message_id > Utility.MAX_PACKET_DEFINITION_SIZE)
                    throw new ArgumentOutOfRangeException(nameof(message_id));

                if (null == stream.Buffer.Array)
                    throw new ArgumentNullException(nameof(stream.Buffer.Array));

                var header_size = Utility.MAX_PACKET_HEADER_SIZE + Utility.MAX_PACKET_HEADER_TYPE;
                var body_size = message.CalculateSize();
                var packet_size = header_size + body_size;

                if (stream.Buffer.Array.Length < packet_size)
                    throw new InvalidOperationException("SendStream.Buffer is too small for the serialized packet");

                Buffer.BlockCopy(BitConverter.GetBytes(header_size), 0, stream.Buffer.Array, offset, Utility.MAX_PACKET_HEADER_SIZE);
                offset += Utility.MAX_PACKET_HEADER_SIZE;

                Buffer.BlockCopy(BitConverter.GetBytes(message_id), 0, stream.Buffer.Array, offset, Utility.MAX_PACKET_HEADER_TYPE);
                offset += Utility.MAX_PACKET_HEADER_TYPE;

                Buffer.BlockCopy(message.ToByteArray(), 0, stream.Buffer.Array, offset, body_size);

                return true;
            }

            // proto 파일 컨버팅시 생성되는 message는 기본생성자를 포함하고 있다 > new() 제약조건 가능 
            // deserialize protobuf message
            //  - 전달받은 버퍼에 담긴 데이터를 메시지로 역직렬화
            public TMessage Deserialize<TMessage>(bool client_message, ref ArraySegment<byte> buffer) 
                where TMessage : IMessage<TMessage>, new()
            {
                if (null == buffer.Array)
                    throw new ArgumentNullException(nameof(buffer));

                int offset = 0;
                var read_span = new ReadOnlySpan<byte>(buffer.Array, buffer.Offset, buffer.Count);

                var packet_size = BitConverter.ToUInt16(read_span.Slice(offset, Utility.MAX_PACKET_HEADER_SIZE));
                offset += Utility.MAX_PACKET_HEADER_SIZE;

                var message_id = BitConverter.ToUInt16(read_span.Slice(offset, Utility.MAX_PACKET_HEADER_TYPE));
                offset += Utility.MAX_PACKET_HEADER_TYPE;

                var header_size = Utility.MAX_PACKET_HEADER_SIZE + Utility.MAX_PACKET_HEADER_TYPE;
                var body_size = packet_size - header_size;

                if (body_size <= 0)
                    throw new InvalidOperationException($"Invalid packet size. size = {packet_size}, header = {header_size},7uk body = {body_size}");

                //var parser = new MessageParser<TMessage>(() => new TMessage());
                //return parser.ParseFrom(buffer.Array, header_size, body_size);
                var parser = client_message
                            ? ProtoMessageParser.GetClientParser(message_id)
                            : ProtoMessageParser.GetServerParser(message_id);

                if (parser == null)
                    throw new InvalidOperationException($"Invalid packet type. Message ID: {message_id}, Client: {(client_message ? "True" : "False")}");

                return (TMessage)parser.ParseFrom(buffer.Array, header_size, body_size);
            }
        }

        ``` 

11. ObjectPool
    1. 정의
        - `Microsoft.Extensions.ObjectPool을 이용한 오브젝트 풀`
    2. 위치
        - `MyGameServer\ServerEngine\Common\ObjectPool.cs`
    3. 특징
        - SocketAsyncEventArgs, Stream 관련 ObjectPool 사용 
        - Microsoft.Extensions.ObjectPool을 이용한 Non-GC Target 오브젝트 및 GC Target 오브젝트에 대한 Pool 클래스를 정의
          - 내부 객체를 제네릭 타입 매개변수에 대한 배열 (T[])로 관리
          - Get() >> 배열을 순회하며 배열에 대한 원소에 접근 시 lock-free 형태의 Interlocked를 통해 원자적으로 요소에 접근하여 대상을 획득 (Interlocked.Exchange 사용)
          - Return() >> 배열을 순회하며 배열에 대한 원소에 접근 시 lock-free 형태의 Interlocked를 통해 null 값의 빈 공간이 있다면 풀에 반환 (Interlocked.CompareExchange 사용)
          - 풀링 정책을 정하여 사용자 정의에 맞게 객체를 Create 가능
          - `즉, MS의 ObjectPool을 사용한 이유는 최대한 lock-free하게 빈번하게 작동되는 풀링 객체 사용 및 반환 작업을 할 수 있어 성능면에서 커스텀 ObjectPool을 구현하는 것보다 유리하다고 판단되었기 때문이다`
        - Microsoft.Extensions.ObjectPool에서는 객체 사용 및 반환에 대한 기능만 구현되어 있어 추가 기능은 아래의 래퍼 클래스에서 구현
          - `DisposableObjectPool`은 제네릭 타입에 GC의 대상이 아닌 IDisposable을 상속하고있는 `비관리 리소스가 대상으로 오며 풀링 객체 사용, 반환, 최대 풀링 객체 갯수, 현재 사용 중인 풀링 객체 갯수 등을 지원`
          - `NonDisposableObjectPool`은 제네릭 타입에 GC의 대상인 `관리 리소스가 대상으로 오며 풀링 객체 사용, 반환, 최대 풀링 객체 갯수, 현재 사용 중인 풀링 객체 갯수 등을 지원`
            
           ![stream(send_recv)](https://github.com/user-attachments/assets/5e1a543b-e7e8-4751-b2f9-f4a620ce0cfc)

            ```c#
            #region ObjectPool - GC Target Object
            public class NonDisposableObjectPool<T> : DefaultObjectPool<T> where T : class
            {
                private volatile int m_count = 0;
                private int m_capacity = 0;

                #region property
                public int Count => m_count;
                public int Capacity => m_capacity;
                #endregion

                public NonDisposableObjectPool(IPooledObjectPolicy<T> policy, int maxiumRetained) 
                    : base(policy, maxiumRetained)
                {
                    m_capacity = maxiumRetained;
                }

                public new T Get()
                {
                    var item = base.Get();
                    
                    Interlocked.Increment(ref m_count);
                    return item;
                }

                public new void Return(T obj)
                {
                    Interlocked.Decrement(ref m_count);

                    base.Return(obj);
                }
            }
            #endregion

            #region ObjectPool - GC Non-Target Object
            public class DisposableObjectPool<T> : DefaultObjectPool<T>, IDisposable where T : class, IDisposable
            {
                private ConcurrentBag<T> m_pools;
                private int m_capacity = 0;
                
                private volatile int m_disposed = 0;
                private volatile int m_count = 0;

                #region property
                // thread-safe (volatile read)
                public int Count => m_count;
                public int Capacity => m_capacity;
                public bool IsDisposed => 0 == m_disposed ? false : true;
                #endregion

                public DisposableObjectPool(IPooledObjectPolicy<T> policy, int maximumRetained) 
                    : base(policy, maximumRetained) 
                {
                    m_pools = new ConcurrentBag<T>();
                    m_capacity = maximumRetained;
                }

                public new T Get()
                {
                    if (IsDisposed)
                        throw new ObjectDisposedException(nameof(DisposableObjectPool<T>));

                    var item = base.Get();
                    m_pools.Add(item);

                    Interlocked.Increment(ref m_count);

                    return item;
                }

                public new void Return(T obj)
                {
                    if (IsDisposed)
                        throw new ObjectDisposedException(nameof(DisposableObjectPool<T>));

                    Interlocked.Decrement(ref m_count);

                    base.Return(obj);
                }

                public virtual void Dispose()
                {
                    if (IsDisposed)
                        throw new ObjectDisposedException(nameof(DisposableObjectPool<T>));

                    foreach (var item in m_pools)
                        item.Dispose();

                    m_pools.Clear();

                    Interlocked.Exchange(ref m_disposed, 1);
                }
            }
            #endregion
            ```

12. ConfigLoader
    1. 정의 
        - `config load 관련 작업을 진행하는 클래스`
    2. 위치
        - `MyGameServer\ServerEngine\Config\ConfigLoader.cs` 
        - `MyGameServer\ServerEngine\Config\ConfigEtc.cs`
           - config_etc 파일 정의 (pool, redis 등과 관련된 config 옵션 존재)
        - `MyGameServer\ServerEngine\Config\ConfigNetwork.cs` 
          - config_network 파일 정의 (socket, listen, network와 관련된 config 옵션 존재)
    3. 특징 
        - json 형태의 파일로 정의된 config 파일들을 읽어올 수 있는 기능을 가진 메서드 정의  
        - config 파일은 서버의 .exe 실행파일이 있는 곳에 /data/config_etc.json or /data/config_network.json 과 같은 형식으로 생성

13. Logger
    1. 정의
       - `서버에서 남겨진 각종 로그들을 기록하기 위해 외부 로거 라이브러리를 사용하여 정의한 로거 클래스`
    2. 위치
       - `MyGameServer\ServerEngine\Log\Logger.cs`   
       - `MyGameServer\ServerEngine\Log\ILogFactory.cs`
       - `MyGameServer\ServerEngine\Log\ConcreteLogger.cs`
    3. 특징
       - Thread-safe한 외부 로거 라이브러리를 사용
       - SeriLog 및 Log4Net을 사용하여 Debug, Info, Warn, Error, Fatal의 5종류의 로그를 출력할 수 있도록 래퍼 클래스 구현 
       - log 파일은 서버의 .exe 실행파일이 있는 곳에 /logs/serilog202408231720 과 같은 형태의 텍스트파일로 기록