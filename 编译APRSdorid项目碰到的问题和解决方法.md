博客：编译APRSdorid项目碰到的问题和解决方法
http://bbs.adsmogo.com/showforum-31.aspx

作者：BI7JTA 2016-3-16

scalac:
   
[scalac]Compiling 49 source files to /work_public/demo_aprs2/aprsdroid/bin/classes
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/AprsPacket.scala:11: warning: Octal escape literals are deprecated, use \u0000 instead.
   
[scalac]		val call = callssid.split("-")(0).toUpperCase() + "\0"
   
[scalac]                                                                   ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/StationListAdapter.scala:88: error: identifier expected but ',' found.
   
[scalac]		distage.setText("%1.1f km %s\n%s".format(dist(0)/1000., getBearing(dist(1)), age))
   
[scalac]                                                                      ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/StorageDatabase.scala:309: error: identifier expected but ')' found.
   
[scalac]		val corr = (cos(Pi*lat/180000000.)*cos(Pi*lat/180000000.)*100).toInt
   
[scalac]                                                 ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/StorageDatabase.scala:309: error: identifier expected but ')' found.
   
[scalac]		val corr = (cos(Pi*lat/180000000.)*cos(Pi*lat/180000000.)*100).toInt
   
[scalac]                                                                        ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/StorageDatabase.scala:320: error: identifier expected but ')' found.
   
[scalac]		val corr = (cos(Pi*lat/180000000.)*cos(Pi*lat/180000000.)*100).toInt
   
[scalac]                                                 ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/StorageDatabase.scala:320: error: identifier expected but ')' found.
   
[scalac]		val corr = (cos(Pi*lat/180000000.)*cos(Pi*lat/180000000.)*100).toInt
   
[scalac]                                                                        ^
   
[scalac]one warning found
   
[scalac]5 errors found

**解决方法：

http://bbs.adsmogo.com/showforum-31.aspx

1，使用1.7 for mac版本的jdk，1.8的会报错，更改ant的启动脚本的JAVA_HOME变量即可；

2，地图问题，需要安装adt并使用编译环境 Google Inc.:Google APIs:19

**新增一个文件local.properties，加入android sdk目录和Google map key，注意需要屏蔽build.xml的系统变了ANDROID_HOME的检查，否则报错。

sdk.dir=/work_tools/adt-bundle-mac-x86_64-20131030/sdk

mapsApiKey=AIzaSyBpmgUMrxAOvsUuk3_fhMR8z_-Oq9rb32Y


<!-- 注释一下ANDROID_HOME的环境变量检查 -->

    <property environment="env" />

    <condition property="sdk.dir" value="${env.ANDROID_HOME}">

        <isset property="env.ANDROID_HOME" />

    </condition>


另外有一个简版的 APRSdroid纯Java环境的项目，去掉了TNC和外设，只能登录APRS-IS服务器，可以收发信标和消息，大家可以参考，我更喜欢玩TNC脱网，如果只玩联网，微信足以。
原库在Google，我拉取到github

https://github.com/huanghuorong/aprsdroid-k4jcw

scalac:
   
[scalac]Compiling 49 source files to /work_public/demo_aprs2/aprsdroid/bin/classes
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/AprsPacket.scala:11: warning: Octal escape literals are deprecated, use \u0000 instead.
   
[scalac]      val call = callssid.split("-")(0).toUpperCase() + "\0"
   
[scalac]                                                                   ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/AprsPacket.scala:81: warning: This catches all Throwables. If this is really intended, use `case _ : Throwable` to clear this warning.
   
[scalac]         case _ => return (splits(0), defaultport)
   
[scalac]                             ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/PrefsWrapper.scala:16: warning: This catches all Throwables. If this is really intended, use `case _ : Throwable` to clear this warning.
   
[scalac]      try { prefs.getString(key, null).trim.toInt } catch { case _ => defValue }
   
[scalac]                                                                           ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/AprsService.scala:222: error: object ops is not a member of package concurrent
   
[scalac]      scala.concurrent.ops.spawn {
   
[scalac]                                 ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/MessageActivity.scala:167: warning: a pure expression does nothing in statement position; you may be omitting necessary parentheses
   
[scalac]         true
   
[scalac]                        ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/MessageActivity.scala:168: warning: a pure expression does nothing in statement position; you may be omitting necessary parentheses
   
[scalac]      case _ => false
   
[scalac]                          ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/PrefsWrapper.scala:21: warning: This catches all Throwables. If this is really intended, use `case _ : Throwable` to clear this warning.
   
[scalac]      try { prefs.getString(key, null).trim.toFloat } catch { case _ => defValue }
   
[scalac]                                                                             ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/StationListAdapter.scala:86: error: value android is not a member of Int
   
[scalac]possible cause: maybe a semicolon is missing before `value android'?
   
[scalac]      android.location.Location.distanceBetween(my_lat/MCD, my_lon/MCD,
   
[scalac]                ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/StationListAdapter.scala:86: error: recursive value MCD needs type
   
[scalac]      android.location.Location.distanceBetween(my_lat/MCD, my_lon/MCD,
   
[scalac]                                                                 ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/backend/AfskUploader.scala:48: warning: value ACTION_SCO_AUDIO_STATE_CHANGED in object AudioManager is deprecated: see corresponding Javadoc for more information.
   
[scalac]         service.registerReceiver(btScoReceiver, new IntentFilter(AudioManager.ACTION_SCO_AUDIO_STATE_CHANGED))
   
[scalac]                                                                                              ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/backend/AprsBackend.scala:63: error: value backend_usb is not a member of object org.aprsdroid.app.R.xml
   
[scalac]         R.xml.backend_usb,
   
[scalac]                              ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/backend/BluetoothTnc.scala:140: warning: This catches all Throwables. If this is really intended, use `case _ : Throwable` to clear this warning.
   
[scalac]                  } catch { case _ => }
   
[scalac]                                                               ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/backend/BluetoothTnc.scala:158: warning: This catches all Throwables. If this is really intended, use `case _ : Throwable` to clear this warning.
   
[scalac]                  } catch { case _ => Log.d(TAG, "Yo dawg! I got an exception while getting an exception!")
   
[scalac]                                                               ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/backend/BluetoothTnc.scala:169: warning: This catches all Throwables. If this is really intended, use `case e : Throwable` to clear this warning.
   
[scalac]         } catch { case e => e.printStackTrace(); conn.socket.close(); "Bluetooth disconnected" }
   
[scalac]                                       ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/backend/TcpUploader.scala:64: error: object ops is not a member of package concurrent
   
[scalac]      scala.concurrent.ops.spawn { conn.shutdown() }
   
[scalac]                                 ^
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/tncproto/KissProto.scala:35: warning: This catches all Throwables. If this is really intended, use `case e : Throwable` to clear this warning.
   
[scalac]                  case e => buf.clear()
   
[scalac]                                                     ^
   
[scalac]11 warnings found
   
[scalac]5 errors found
**解决方法：按照aprsdroid/github/wiki编译说明，使用2.8.2版本的Scala distribution package的三个jar文件编译

   
[scalac]error: error while loading AnnotatedElement, class file '/Library/Java/JavaVirtualMachines/jdk1.8.0_25.jdk/Contents/Home/jre/lib/rt.jar(java/lang/reflect/AnnotatedElement.class)' is broken

   [aapt] Generating resource IDs...

     [aapt] /work_public/demo_aprs2/aprsdroid/bin/AndroidManifest.xml:43: error: Error: No resource found that matches the given name (at 'resource' with value '@xml/device_filter').

BUILD FAILED

/work_tools/adt-bundle-mac-x86_64-20131030/sdk/tools/ant/build.xml:653: The following error occurred while executing this line:

/work_tools/adt-bundle-mac-x86_64-20131030/sdk/tools/ant/build.xml:698: null returned: 1

**解决方法：去adnroid sdk 目录拷贝一个device_filter.xml 文件到 res/xml目录（不保证内容正确性）

scalac:
   
[scalac]Compiling 49 source files to /work_public/demo_aprs2/aprsdroid/bin/classes
   
[scalac]/work_public/demo_aprs2/aprsdroid/src/backend/AprsBackend.scala:63: error: value backend_usb is not a member of object org.aprsdroid.app.R.xml
   
[scalac]         R.xml.backend_usb,
   
[scalac]                              ^
   
[scalac]one error found

BUILD FAILED
/work_public/demo_aprs2/aprsdroid/custom_rules.xml:47: Compile failed with 1 error; see the compiler error output for details.

**解决方法：新建一个 res/xml/backend_usb.xml 文件（不保证内容正确性），内容为空，参考 backend_bluetooth.xml，

编译OK，安装编译后的APk文件即可，有个问题，这个编译版本不能装载Google 离线地图，没有载入的选项，需要研究一下OSM代码。

感叹：作者Georg Lukas 是一名编码大牛，写代码只用vim，不需要IDE，慢慢的崇拜！

附录：作者的博客有点意思，关于为什么要写开源的APRSdorid

https://op-co.de/blog/posts/2_years_of_aprsdroid/

Happy Birthday, APRSdroid (my OSS Scala app for Android)!
