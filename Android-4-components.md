Android 4 components

Activity

Service

BroadcastReceiver

ContentProvider

<p class="p2"><br></p>
<p class="p2"><br></p>

组件 | 作用 | 常用：
-- | -- | --
Activity | 控制界面显示和交互 | 页面切换 用户操作
Service | 处理后台任务 | 音乐播放，文件下载
BroadcastReceiver | 监听全局广播事件 | 网络变化，开机自启
ContentProvider | 管理数据共享 | 联系人，图库，日历等数据访问


<p class="p1"><span class="s1">1️⃣</span> Activity —— <span class="s2">一个界面就是一个</span> Activity</p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">✅</span><span class="s4"> </span>作用：</p>
<p class="p2"><br></p>
<p class="p9"><span class="s4">Activity </span>是<span class="s4"> </span>展示<span class="s4"> UI </span>界面、和用户交互的核心组件。</p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">📱</span><span class="s4"> </span>你打开一个<span class="s4"> app </span>首页、点击去设置页，每一页就是一个<span class="s4"> Activity</span>。</p>
<p class="p2"><br></p>
<p class="p1"><span class="s1">2️⃣</span> Service —— <span class="s2">后台默默干活的小能手</span></p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">✅</span><span class="s4"> </span>作用：</p>
<p class="p2"><br></p>
<p class="p9"><span class="s4">Service </span>是在没有界面的情况下处理后台任务的组件，比如：</p>
<p class="p1"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span><span class="s2">播放音乐（</span>Spotify<span class="s2">）</span></p>
<p class="p9"><span class="s4"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span></span>下载大文件（浏览器）</p>
<p class="p1"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span><span class="s2">上传照片（</span>Google Photos<span class="s2">）</span></p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">📦</span><span class="s4"> </span>示例代码：</p>
<p class="p1">class MyService : Service() {</p>
<p class="p1"><span class="Apple-converted-space">    </span>override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {</p>
<p class="p1"><span class="Apple-converted-space">        </span>// <span class="s2">执行后台任务</span></p>
<p class="p1"><span class="Apple-converted-space">        </span>return START_STICKY</p>
<p class="p1"><span class="Apple-converted-space">    </span>}</p>
<p class="p1"><span class="Apple-converted-space">    </span>override fun onBind(intent: Intent?): IBinder? = null</p>
<p class="p1">}</p>
<p class="p1"><span class="s1">👉</span> <span class="s2">可以用</span> startService() <span class="s2">启动，或者</span> bindService() <span class="s2">绑定交互。</span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1">3️⃣</span> BroadcastReceiver —— <span class="s2">监听全局事件的</span>“<span class="s2">收音机</span>”</p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">✅</span><span class="s4"> </span>作用：</p>
<p class="p2"><br></p>
<p class="p1">BroadcastReceiver <span class="s2">用于监听</span> Android <span class="s2">系统或应用内部广播的消息。</span></p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">📣</span><span class="s4"> </span>场景举例：</p>
<p class="p9"><span class="s4"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span></span>电池电量低了（系统发广播）</p>
<p class="p9"><span class="s4"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span></span>收到一条通知（应用发广播）</p>
<p class="p9"><span class="s4"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span></span>网络连接状态变化</p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">📦</span><span class="s4"> </span>示例代码：</p>
<p class="p2"><br></p>
<p class="p1">class NetworkReceiver : BroadcastReceiver() {</p>
<p class="p1"><span class="Apple-converted-space">    </span>override fun onReceive(context: Context, intent: Intent) {</p>
<p class="p1"><span class="Apple-converted-space">        </span>val isConnected = // <span class="s2">检查网络状态</span></p>
<p class="p1"><span class="Apple-converted-space">    </span>}</p>
<p class="p1">}</p>
<p class="p2"><br></p>
<p class="p1">&lt;receiver android:name=".NetworkReceiver"&gt;</p>
<p class="p1"><span class="Apple-converted-space">    </span>&lt;intent-filter&gt;</p>
<p class="p1"><span class="Apple-converted-space">        </span>&lt;action android:name="android.net.conn.CONNECTIVITY_CHANGE" /&gt;</p>
<p class="p1"><span class="Apple-converted-space">    </span>&lt;/intent-filter&gt;</p>
<p class="p1">&lt;/receiver&gt;</p>
<p class="p2"><br></p>
<p class="p1"><span class="s1">4️⃣</span> ContentProvider —— <span class="s2">数据共享专用通道</span></p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">✅</span><span class="s4"> </span>作用：</p>
<p class="p2"><br></p>
<p class="p9">像刚刚讲的，<span class="s4">ContentProvider </span>是用来在应用之间共享结构化数据的。</p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">📦</span><span class="s4"> </span>示例调用代码：</p>
<p class="p1">val cursor = contentResolver.query(</p>
<p class="p1"><span class="Apple-converted-space">    </span>ContactsContract.Contacts.CONTENT_URI,</p>
<p class="p1"><span class="Apple-converted-space">    </span>null, null, null, null</p>
<p class="p1">)</p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">👉</span><span class="s4"> </span>比较高级，常用于：</p>
<p class="p1"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>App <span class="s2">模块间共享数据</span></p>
<p class="p9"><span class="s4"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span></span>授权临时文件给别的<span class="s4"> app</span>（比如分享照片给微信）<span class="s4"><span class="Apple-converted-space"> </span></span></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1">✅</span> <span class="s2">什么是</span> ContentProvider<span class="s2">？</span></p>
<p class="p2"><br></p>
<p class="p1">ContentProvider <span class="s2">是用来在应用之间共享数据的组件。</span></p>
<p class="p2"><br></p>
<p class="p9">比如：一个<span class="s4"> app</span>（比如系统的<span class="s4">“</span>联系人<span class="s4">”</span>）愿意把联系人信息共享给别的<span class="s4"> app</span>（比如微信、短信），那它就会通过<span class="s4"> ContentProvider </span>来提供访问入口。</p>
<p class="p2"><br></p>
<p class="p10">⸻</p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">📦</span><span class="s4"> </span>举个例子</p>
<p class="p2"><br></p>
<p class="p9">假设你在写一个聊天<span class="s4"> app</span>，需要读取手机联系人来显示<span class="s4">“</span>你认识谁也在用这个<span class="s4"> app”</span>。这个时候你会通过<span class="s4"> </span>系统的联系人<span class="s4"> ContentProvider </span>来读取数据。</p>
<p class="p2"><br></p>
<p class="p1">val cursor = contentResolver.query(</p>
<p class="p1"><span class="Apple-converted-space">    </span>ContactsContract.Contacts.CONTENT_URI,</p>
<p class="p1"><span class="Apple-converted-space">    </span>null, null, null, null</p>
<p class="p1">)</p>
<p class="p2"><br></p>
<p class="p1"><span class="s2">这个</span> CONTENT_URI <span class="s2">就是一个公开的</span> ContentProvider <span class="s2">的入口，</span>Android <span class="s2">系统内置的。</span></p>
<p class="p2"><br></p>
<p class="p9"><span class="s1">🔐</span><span class="s4"> </span>安全相关</p>
<p class="p2"><br></p>
<p class="p1"><span class="s2">因为</span> ContentProvider <span class="s2">会暴露数据给外部</span> app<span class="s2">，所以</span> Android <span class="s2">提供了很多</span> <span class="s2">权限机制来保护：</span></p>
<p class="p1"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>readPermission / writePermission</p>
<p class="p1"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span>URI <span class="s2">授权控制（</span>grantUriPermission<span class="s2">）</span></p>
<p class="p9"><span class="s4"><span class="Apple-tab-span">	</span>•<span class="Apple-tab-span">	</span></span>限制访问范围和可见性<span class="s4"><span class="Apple-converted-space"> </span></span></p>
<p class="p2"><span class="Apple-converted-space"> </span></p>
</body>
</html>
