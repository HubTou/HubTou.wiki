# Trying to make an Hytale server on FreeBSD
After registering for participation in a beta test program a long long time ago, [Hytale](https://hytale.com/) finally made a surprise appearance at the beginning of January 2026.

Even though the game is still in early access, it's very pleasant, almost bug free (only found 1 which was speedily corrected) and offers a welcome improvement over Minecraft/Luanti.

There are also already [an incredible number of mods and extensions](https://github.com/search?q=hytale&type=repositories) available for it!

So I decided to give a try to the server version on my favourite operating system.

## 1. Getting the installer
On the publisher's web site, there's a tutorial explaining [How to create a Hytale Server](https://hytale.game/en/create-server-hytale-guide/), as well as an [Hytale Server Manual](https://support.hytale.com/hc/en-us/articles/45326769420827-Hytale-Server-Manual).

The first thing to do is to download the game installer:
```bash
$ fetch https://downloader.hytale.com/hytale-downloader.zip
hytale-downloader.zip                                 9492 kB   80 MBps    00s
$ unzip hytale-downloader.zip
Archive:  hytale-downloader.zip
 extracting: hytale-downloader-linux-amd64
 extracting: hytale-downloader-windows-amd64.exe
 extracting: QUICKSTART.md
$ ls -l
total 26832
-rwxr-xr-x  1 hytale1 hytale1 8754573 11 janv. 18:09 hytale-downloader-linux-amd64
-rwxr-xr-x  1 hytale1 hytale1 8830064 11 janv. 18:09 hytale-downloader-windows-amd64.exe
-rw-r--r--  1 hytale1 hytale1 9720438 11 janv. 18:09 hytale-downloader.zip
-rw-r--r--  1 hytale1 hytale1    2966 11 janv. 18:09 QUICKSTART.md
$ rm hytale-downloader-windows-amd64.exe hytale-downloader.zip
$ file hytale-downloader-linux-amd64
hytale-downloader-linux-amd64: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, BuildID[sha1]=781ed188be541ae12e18af72e304311d442ee87a, with debug_info, not stripped
```

So the installer is a Linux binary. As I had not yet configured the [Linux binary compatibility](https://docs.freebsd.org/en/books/handbook/linuxemu/) layer, I ran the following commands as root:
```bash
# sysrc linux_enable="YES"
# service linux start
```

I was then able to try some of the commands described in the QUICKSTART.md file:
```bash
$ hytale-downloader-linux-amd64 -version
2026.01.09-49e5904
$ hytale-downloader-linux-amd64 -print-version
Please visit the following URL to authenticate:
https://oauth.accounts.hytale.com/oauth2/device/verify?user_code=WYxs7WCW
Or visit the following URL and enter the code:
https://oauth.accounts.hytale.com/oauth2/device/verify
Authorization code: WYxs7WCW
2026.02.06-aa1b071c2
$ hytale-downloader-linux-amd64
downloading latest ("release" patchline) to "2026.02.06-aa1b071c2.zip"
[==================================================] 100.0% (1.4 GB / 1.4 GB)
validating checksum...
successfully downloaded "release" patchline (version 2026.02.06-aa1b071c2)
$ ls -l
total 1469156
-rw-r--r--  1 hytale1 hytale1 1495146066  9 févr. 22:27 2026.02.06-aa1b071c2.zip
-rwxr-xr-x  1 hytale1 hytale1    8754573 11 janv. 18:09 hytale-downloader-linux-amd64
-rw-r--r--  1 hytale1 hytale1       2966 11 janv. 18:09 QUICKSTART.md
```

As you can read in the second command, I had to fire up a Web browser to authenticate on Hytale servers.

Then I had to extract the installer:
```bash
$ unzip 2026.02.06-aa1b071c2.zip
Archive:  2026.02.06-aa1b071c2.zip
 extracting: Server/HytaleServer.aot
 extracting: Server/HytaleServer.jar
 extracting: Server/Licenses/apache license, version 2.0 - license-2.0.html
 extracting: Server/Licenses/apache license, version 2.0 - license-2.0.txt
 extracting: Server/Licenses/apache-2.0 - license-2.0.txt
 extracting: Server/Licenses/bouncy castle licence - licence.html
 extracting: Server/Licenses/bsd 2-clause license - bsd-2-clause.html
 extracting: Server/Licenses/bsd-3-clause - bsd-3-clause.html
 extracting: Server/Licenses/licenses.xml
 extracting: Server/Licenses/mit - mit-license.html
 extracting: Server/Licenses/mit license - license.html
 extracting: Server/Licenses/the apache software license, version 2.0 - license-2.0.txt
 extracting: Server/Licenses/the mit license - mit.html
 extracting: Assets.zip
 extracting: start.sh
 extracting: start.bat
$ ls -lR
total 4912720
-rw-r--r--  1 hytale1 hytale1 1495146066  9 févr. 22:27 2026.02.06-aa1b071c2.zip
-rw-r--r--  1 hytale1 hytale1 3525263666 30 nov.   1979 Assets.zip
-rwxr-xr-x  1 hytale1 hytale1    8754573 11 janv. 18:09 hytale-downloader-linux-amd64
-rw-r--r--  1 hytale1 hytale1       2966 11 janv. 18:09 QUICKSTART.md
drwxr-xr-x  3 hytale1 hytale1        512  9 févr. 22:41 Server
-rw-r--r--  1 hytale1 hytale1       2342 30 nov.   1979 start.bat
-rw-r--r--  1 hytale1 hytale1       2743 30 nov.   1979 start.sh

./Server:
total 202180
-rw-r--r--  1 hytale1 hytale1 123162624 30 nov.   1979 HytaleServer.aot
-rw-r--r--  1 hytale1 hytale1  83767284 30 nov.   1979 HytaleServer.jar
drwxr-xr-x  2 hytale1 hytale1      1024  9 févr. 22:41 Licenses

./Server/Licenses:
total 976
-rw-r--r--  1 hytale1 hytale1  36649 30 nov.   1979 apache license, version 2.0 - license-2.0.html
-rw-r--r--  1 hytale1 hytale1  11358 30 nov.   1979 apache license, version 2.0 - license-2.0.txt
-rw-r--r--  1 hytale1 hytale1  11358 30 nov.   1979 apache-2.0 - license-2.0.txt
-rw-r--r--  1 hytale1 hytale1   5413 30 nov.   1979 bouncy castle licence - licence.html
-rw-r--r--  1 hytale1 hytale1 175564 30 nov.   1979 bsd 2-clause license - bsd-2-clause.html
-rw-r--r--  1 hytale1 hytale1 174251 30 nov.   1979 bsd-3-clause - bsd-3-clause.html
-rw-r--r--  1 hytale1 hytale1  17102 30 nov.   1979 licenses.xml
-rw-r--r--  1 hytale1 hytale1 173534 30 nov.   1979 mit - mit-license.html
-rw-r--r--  1 hytale1 hytale1 191085 30 nov.   1979 mit license - license.html
-rw-r--r--  1 hytale1 hytale1  11358 30 nov.   1979 the apache software license, version 2.0 - license-2.0.txt
-rw-r--r--  1 hytale1 hytale1 173533 30 nov.   1979 the mit license - mit.html
```

## 2. Trying to run the server
The documentation mentions that the server is a Java application, requesting a JDK 25:
```bash
$ java --version
openjdk 25.0.1 2025-10-21
OpenJDK Runtime Environment (build 25.0.1+8-freebsd-1)
OpenJDK 64-Bit Server VM (build 25.0.1+8-freebsd-1, mixed mode, sharing)
```

OK, let's go for it:
```bash
$ cd Server/
$ java -jar HytaleServer.jar --assets ../Assets.zip
[2026/02/09 21:47:32   INFO] [Hytale] Logger Initialized
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::loadLibrary has been called by io.netty.util.internal.NativeLibraryUtil in an unnamed module (file:/home/hytale1/attempt_2/Server/HytaleServer.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

[2026/02/09 21:47:32 SEVERE]   [SERR] java.lang.UnsatisfiedLinkError: failed to load the required native library
[2026/02/09 21:47:32 SEVERE]   [SERR]   at io.netty.handler.codec.quic.Quic.ensureAvailability(Quic.java:87)
[2026/02/09 21:47:32 SEVERE]   [SERR]   at com.hypixel.hytale.server.core.HytaleServer.<init>(HytaleServer.java:145)
[2026/02/09 21:47:32 SEVERE]   [SERR]   at com.hypixel.hytale.LateMain.lateMain(LateMain.java:54)
[2026/02/09 21:47:32 SEVERE]   [SERR]   at com.hypixel.hytale.Main.main(Main.java:43)
[2026/02/09 21:47:32 SEVERE]   [SERR] Caused by: java.lang.UnsatisfiedLinkError: could not load a native library: netty_quiche42_freebsd_x86_64
[2026/02/09 21:47:32 SEVERE]   [SERR]   at io.netty.util.internal.NativeLibraryLoader.load(NativeLibraryLoader.java:244)
[2026/02/09 21:47:32 SEVERE]   [SERR]   at io.netty.handler.codec.quic.Quiche.loadNativeLibrary(Quiche.java:82)
[2026/02/09 21:47:32 SEVERE]   [SERR]   at io.netty.handler.codec.quic.Quiche.<clinit>(Quiche.java:61)
[2026/02/09 21:47:32 SEVERE]   [SERR]   at io.netty.handler.codec.quic.Quic.<clinit>(Quic.java:46)
[2026/02/09 21:47:32 SEVERE]   [SERR]   ... 3 more
[2026/02/09 21:47:32 SEVERE]   [SERR] Caused by: java.io.FileNotFoundException: META-INF/native/libnetty_quiche42_freebsd_x86_64.so
[2026/02/09 21:47:32 SEVERE]   [SERR]   at io.netty.util.internal.NativeLibraryLoader.load(NativeLibraryLoader.java:189)
[2026/02/09 21:47:32 SEVERE]   [SERR]   ... 6 more
[2026/02/09 21:47:32 SEVERE]   [SERR]   Suppressed: java.lang.UnsatisfiedLinkError: no netty_quiche42_freebsd_x86_64 in java.library.path: /usr/java/packages/lib/amd64:/usr/lib:/usr/local/lib
[2026/02/09 21:47:32 SEVERE]   [SERR]           at java.base/java.lang.ClassLoader.loadLibrary(ClassLoader.java:2285)
[2026/02/09 21:47:32 SEVERE]   [SERR]           at java.base/java.lang.Runtime.loadLibrary0(Runtime.java:822)
[2026/02/09 21:47:32 SEVERE]   [SERR]           at java.base/java.lang.System.loadLibrary(System.java:1685)
[2026/02/09 21:47:32 SEVERE]   [SERR]           at io.netty.util.internal.NativeLibraryUtil.loadLibrary(NativeLibraryUtil.java:38)
[2026/02/09 21:47:32 SEVERE]   [SERR]           at io.netty.util.internal.NativeLibraryLoader.loadLibrary(NativeLibraryLoader.java:395)
[2026/02/09 21:47:32 SEVERE]   [SERR]           at io.netty.util.internal.NativeLibraryLoader.load(NativeLibraryLoader.java:166)
[2026/02/09 21:47:32 SEVERE]   [SERR]           ... 6 more
[2026/02/09 21:47:32 SEVERE]   [SERR]           Suppressed: java.lang.UnsatisfiedLinkError: no netty_quiche42_freebsd_x86_64 in java.library.path: /usr/java/packages/lib/amd64:/usr/lib:/usr/local/lib
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at java.base/java.lang.ClassLoader.loadLibrary(ClassLoader.java:2285)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at java.base/java.lang.Runtime.loadLibrary0(Runtime.java:822)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at java.base/java.lang.System.loadLibrary(System.java:1685)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at io.netty.util.internal.NativeLibraryUtil.loadLibrary(NativeLibraryUtil.java:38)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at java.base/jdk.internal.reflect.DirectMethodHandleAccessor.invoke(DirectMethodHandleAccessor.java:104)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at java.base/java.lang.reflect.Method.invoke(Method.java:565)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at io.netty.util.internal.NativeLibraryLoader$1.run(NativeLibraryLoader.java:421)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at java.base/java.security.AccessController.doPrivileged(AccessController.java:74)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at io.netty.util.internal.NativeLibraryLoader.loadLibraryByHelper(NativeLibraryLoader.java:413)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   at io.netty.util.internal.NativeLibraryLoader.loadLibrary(NativeLibraryLoader.java:387)
[2026/02/09 21:47:32 SEVERE]   [SERR]                   ... 7 more
```

This immediately result in a crash!

The error message is pretty clear:
```
java.lang.UnsatisfiedLinkError: failed to load the required native library
Caused by: java.lang.UnsatisfiedLinkError: could not load a native library: netty_quiche42_freebsd_x86_64
Caused by: java.io.FileNotFoundException: META-INF/native/libnetty_quiche42_freebsd_x86_64.so
```

Fortunately, another user called PaddyMac has already written a quick guide [How to run a Hytale dedicated server on FreeBSD](https://forums.freebsd.org/threads/how-to-run-a-hytale-dedicated-server-on-freebsd.101510/).

## 3. Compiling the required netty_quiche42 library
Checking the [Netty project](https://github.com/netty/netty/) GitHub, I see on the [release page](https://github.com/netty/netty/tags) that there's an 4.2.10 version available, however I will stick with the 4.2.9 version which was used by Hytale.

```bash
$ fetch https://github.com/netty/netty/archive/refs/tags/netty-4.2.9.Final.tar.gz
fetch: https://github.com/netty/netty/archive/refs/tags/netty-4.2.9.Final.tar.gz: size of remote file is not known
netty-4.2.9.Final.tar.gz                              3763 kB 7425 kBps    01s
$ tar xzf netty-4.2.9.Final.tar.gz
$ cd netty-netty-4.2.9.Final/codec-native-quic/
$ mvn clean install -DskipTests -Dlibssl=libssl.a -Dlibcrypto=libcrypto.a -Dlibquiche=libquiche.a
$ cp target/netty-codec-native-quic-4.2.9.Final-freebsd-x86_64.jar ../..
$ cd ../..
```

We now need to reinsert it into HytaleServer.jar:
```bash
$ zip -d HytaleServer.jar "META-INF/native/libnetty_quiche42_linux_x86_64.so"
deleting: META-INF/native/libnetty_quiche42_linux_x86_64.so
$ unzip -j netty-codec-native-quic-4.2.9.Final-freebsd-x86_64.jar META-INF/native/libnetty_quiche42_freebsd_x86_64.so
Archive:  netty-codec-native-quic-4.2.9.Final-freebsd-x86_64.jar
 extracting: libnetty_quiche42_freebsd_x86_64.so
$ mkdir -p META-INF/native
$ mv libnetty_quiche42_freebsd_x86_64.so META-INF/native/
$ zip -u HytaleServer.jar META-INF/native/libnetty_quiche42_freebsd_x86_64.so
  adding: META-INF/native/libnetty_quiche42_freebsd_x86_64.so (deflated 69%)
```

## 4. Trying to run the server again
```bash
$  java -jar HytaleServer.jar --assets ../Assets.zip
[2026/02/09 22:27:53   INFO] [Hytale] Logger Initialized
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::loadLibrary has been called by io.netty.util.internal.NativeLibraryUtil in an unnamed module (file:/home/hytale1/attempt_2/Server/HytaleServer.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

[2026/02/09 22:27:54   INFO]           [HytaleServer] Starting HytaleServer
[2026/02/09 22:27:54   INFO]           [HytaleServer] Loading config...
[2026/02/09 22:27:54   INFO]           [HytaleServer] Authentication mode: AUTHENTICATED
[2026/02/09 22:27:54   INFO]      [ServerAuthManager] No server tokens configured. Use /auth login to authenticate, or provide tokens via CLI/environment.
[2026/02/09 22:27:54   INFO]      [ServerAuthManager] Server session ID: 6c3590f0-36be-4bcd-8cbd-d2f7aa271dd8
[2026/02/09 22:27:54   INFO]           [HytaleServer] Enabling Sentry
[2026/02/09 22:27:54   WARN]           [HardwareUtil] Failed to get Hardware UUID
java.lang.RuntimeException: Unknown OS!
        at com.hypixel.hytale.common.util.HardwareUtil.getUUID(HardwareUtil.java:165)
        at com.hypixel.hytale.server.core.HytaleServer.lambda$new$1(HytaleServer.java:264)
        at io.sentry.Scopes.configureScope(Scopes.java:731)
        at io.sentry.Sentry.configureScope(Sentry.java:1114)
        at io.sentry.Sentry.configureScope(Sentry.java:1104)
        at com.hypixel.hytale.server.core.HytaleServer.<init>(HytaleServer.java:263)
        at com.hypixel.hytale.LateMain.lateMain(LateMain.java:54)
        at com.hypixel.hytale.Main.main(Main.java:43)

WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::objectFieldOffset has been called by com.hypixel.fastutil.ints.Int2ObjectConcurrentHashMap (file:/home/hytale1/attempt_2/Server/HytaleServer.jar)
WARNING: Please consider reporting this to the maintainers of class com.hypixel.fastutil.ints.Int2ObjectConcurrentHashMap
WARNING: sun.misc.Unsafe::objectFieldOffset will be removed in a future release
[2026/02/09 22:27:55   INFO]           [HytaleServer] Booting up HytaleServer - Version: 2026.02.06-aa1b071c2, Revision: aa1b071c2e218ca6677ce7d0f612c8700373db8a
[2026/02/09 22:27:55   INFO]           [HytaleServer] Setup phase...
[2026/02/09 22:27:55   INFO]          [PluginManager] Loading pending core plugins!
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:ConsoleModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:PermissionsModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:UpdateModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:FlyCameraModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:AssetModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:CommonAssetModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:CosmeticsModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:ServerManager
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:I18nModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:ItemModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:BlockTypeModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:LegacyModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:BlockModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:BlockStateModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:CollisionModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:BlockSetModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:MigrationModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:BlockHealthModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:PrefabSpawnerModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:TimeModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:InteractionModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:EntityModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:EntityStatsModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:EntityUIModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:DamageModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:SplitVelocity
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:StaminaModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:DebugPlugin
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:ProjectileModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:ServerPlayerListModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:AccessControlModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:SingleplayerModule
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Universe
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:ConnectedBlocksModule
[2026/02/09 22:27:55   INFO]          [PluginManager] Loading pending classpath plugins!
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:AssetEditor
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:BlockSpawner
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:BlockTick
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:BlockPhysics
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:BuilderTools
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Crafting
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:CommandMacro
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Instances
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:LANDiscovery
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:NPC
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:NPCObjectives
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:ObjectiveReputation
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Objectives
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:ObjectiveShop
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Path
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Reputation
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:NPCReputation
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Shop
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:ShopReputation
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:NPCShop
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:NPCEditor
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Stash
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:TagSet
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Teleport
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Fluid
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Weather
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:WorldGen
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Farming
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Camera
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:WorldLocationCondition
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:NPCCombatActionEvaluator
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Model
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Mantling
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:SafetyRoll
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:SprintForce
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:CrouchSlide
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Parkour
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Mounts
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:HytaleGenerator
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Teleporter
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Memories
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Deployables
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Portals
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Beds
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:Ambience
[2026/02/09 22:27:55   INFO]          [PluginManager] - Hytale:CreativeHub
[2026/02/09 22:27:55   INFO]          [AssetModule|P] Asset monitor enabled!
[2026/02/09 22:27:55   INFO]          [AssetModule|P] Loaded pack: Hytale:Hytale from Assets.zip
[2026/02/09 22:27:55   INFO]          [AssetModule|P] Loading packs from directory: mods
[2026/02/09 22:27:55   INFO]        [ConsoleModule|P] Setup console with type: xterm
> [2026/02/09 22:27:56   INFO]      [ServerAuthManager] Server certificate set: CN=localhost
[2026/02/09 22:27:56   INFO]          [QUICTransport] Server certificate registered for mutual auth, fingerprint: ugjfiRgQ6kD-2Rb2tNKjukK959oJGrTULYKzP3lm7ak
[2026/02/09 22:27:56   INFO]          [QUICTransport] Using IPv4 Datagram Channel: NioDatagramChannel(INET)...
[2026/02/09 22:27:56   INFO]          [QUICTransport] Using IPv6 Datagram Channel: NioDatagramChannel(INET6)...
[2026/02/09 22:27:56   WARN] [io.netty.bootstrap.Bootstrap] Unknown channel option 'IP_DONTFRAGMENT' for channel '[id: 0xbf776cb3]' of type 'class io.netty.channel.socket.nio.NioDatagramChannel'
[2026/02/09 22:27:56   WARN] [io.netty.bootstrap.Bootstrap] Unknown channel option 'IP_DONTFRAGMENT' for channel '[id: 0x5ff158e9]' of type 'class io.netty.channel.socket.nio.NioDatagramChannel'
[2026/02/09 22:27:56   INFO]              [ServerManager|P] Took 1sec 106ms 886us 503ns to setup transport!
[2026/02/09 22:27:58   INFO]            [ServerAuthManager] Auth credential store: Memory
[2026/02/09 22:27:58   INFO]                 [HytaleServer] Setup phase completed! Boot time 3sec 875ms 733us 960ns
[2026/02/09 22:27:58   INFO]                       [Hytale] Loading common assets from: /
[2026/02/09 22:27:58   INFO]          [CommonAssetModule|P] Took 100ms 871us 329ns to load 22992 assets from CommonAssetsIndex.hashes file.
[2026/02/09 22:27:58   WARN]          [CommonAssetModule|P] Duplicated Asset Count: 933
[2026/02/09 22:27:58   INFO]                       [Hytale] Loading common assets phase completed! Boot time 3sec 977ms 286us 465ns, Took 101ms 292us 760ns
[2026/02/09 22:27:58   INFO]          [AssetRegistryLoader] Loading 91 asset stores...
[2026/02/09 22:27:58   INFO]          [AssetRegistryLoader] Pre-adding assets...
[2026/02/09 22:27:58   INFO]            [CollisionModule|P] Block extents for CollisionSystem is Max=0.0, Min=0.0
[2026/02/09 22:27:58   INFO]                       [Hytale] Loading assets from: /Server
[2026/02/09 22:27:58   INFO]          [AssetRegistryLoader] Loading assets from /Server
[2026/02/09 22:27:58   WARN]          [AssetStore|ModelVFX] Asset key 'test' for file '/Server/Entity/ModelVFX/test.json' has incorrect format! Expected: 'Test'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Furniture_Temple_Light_Statue'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Ingredient_Hay'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Wood_Softwood_Planks'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Furniture_Feran_Bed'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Coop_Chicken'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Gate'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Gate_Open_In'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Gate_Open_Out'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Thin'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Thick'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Corner'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Corner_Thin'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Corner_Thick'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Furniture_Crude_Bed'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Grass'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Dirt'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Dirt_Poisoned'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Mud'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Deco_Bone_Pile'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Deco_Bone_Skulls'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Gravel_Sand'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Dirt'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Clay'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Rock_Stone'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Rock_Marble'
[2026/02/09 22:27:58   WARN]             [BlockSetModule|P] Creating block sets: Failed to find block name 'Rock_Chalk'
[2026/02/09 22:27:58   INFO]            [CollisionModule|P] Block extents for CollisionSystem is Max=3.0, Min=0.0
[2026/02/09 22:27:58   WARN] [AssetStore|WorldStructureAsset] Unused key(s) in 'Interpolation' file /Server/HytaleGenerator/WorldStructures/Dev/Interpolation.json: BiomeTransitions
[2026/02/09 22:27:58   WARN]      [AssetStore|ParticleSystem] Unused key(s) in 'Potion_Health_Implosion' file /Server/Particles/Status_Effect/Potion_Health/Potion_Health_Implosion.particlesystem: Spawners.0.Scale
[2026/02/09 22:27:58   WARN]      [AssetStore|ParticleSystem] Unused key(s) in 'Potion_Stamina_Burst' file /Server/Particles/Status_Effect/Potion_Stamina/Potion_Stamina_Burst.particlesystem: Spawners.0.Scale
[2026/02/09 22:27:58   WARN]      [AssetStore|ParticleSystem] Unused key(s) in 'Potion_Morph_Burst' file /Server/Particles/Status_Effect/Potion_Morph/Potion_Morph_Burst.particlesystem: Spawners.0.Scale
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Plains1_Deeproot_Grasses' file /Server/HytaleGenerator/Assignments/Plains1/Plains1_Deeproot_Grasses.json: FieldFunction.CacheSize
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Runtime_Defect_0' file /Server/HytaleGenerator/Assignments/Dev/Runtime_Defect_0.json: Prop.BoxBlockType
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Volcanic1_Swamp_Bushes_Jungles_Pattern
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Desert1_Oasis_Grasses_Scanner' with asset id 'null
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Runtime_Defect_1' file /Server/HytaleGenerator/Assignments/Dev/Runtime_Defect_1.json: Prop.BoxBlockType
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Plains1_OakPattern_Floor_Grass
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Desert1_Oasis_Grasses' file /Server/HytaleGenerator/Assignments/Desert1/Desert1_Oasis_Grasses.json: $Comments
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Desert1_Boulders_Scanner' with asset id 'null
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Plains1_Mountains_Grasses' file /Server/HytaleGenerator/Assignments/Plains1/Plains1_Mountains_Grasses.json: FieldFunction.CacheSize
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Desert1_Oasis_Boulders' file /Server/HytaleGenerator/Assignments/Desert1/Desert1_Oasis_Boulders.json: $Comments
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Plains1_OakPattern_Floor_Grass
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Desert1_Boab_Scanner' with asset id 'null
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Desert1_Boulders_Scanner
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Desert1_Boulders_Scanner' with asset id 'null
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Plains1_Gorges_Boulder_Scanner' with asset id 'null
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Desert1_Oasis_Flowers' file /Server/HytaleGenerator/Assignments/Desert1/Desert1_Oasis_Flowers.json: $Comments
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Plains1_Oak_Bushes' file /Server/HytaleGenerator/Assignments/Plains1/Plains1_Oak_Bushes.json: FieldFunction.CacheSize
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Plains1_OakPattern_Floor_Grass
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Taiga1_Rivers_Grasses' file /Server/HytaleGenerator/Assignments/Taiga1/Taiga1_Rivers_Grasses.json: $Comments
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Desert1_Palm_Scanner' with asset id 'null
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Desert1_Oasis_Plants_2_Scanner' with asset id 'null
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Desert1_Oasis_Flowers_2' file /Server/HytaleGenerator/Assignments/Desert1/Desert1_Oasis_Flowers_2.json: $Comments
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Desert1_Dry_Scanner' with asset id 'null
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Plains1_Gorges_Tree_Scanner' with asset id 'null
[2026/02/09 22:27:58   WARN]    [AssetStore|AssignmentsAsset] Unused key(s) in 'Desert1_Oasis_Trees_Dry' file /Server/HytaleGenerator/Assignments/Desert1/Desert1_Oasis_Trees_Dry.json: $Comments
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Plains1_Sticks
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Example_Mixer_Gradient' file /Server/HytaleGenerator/Biomes/Examples/Example_Mixer_Gradient.json: Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.2.Inputs.0.CacheSize
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: pattern1
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Something' file /Server/HytaleGenerator/Biomes/Experimental/Something.json: Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.1.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.1.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.1.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Sampled, Terrain.Density.Inputs.0.Inputs.0.Inputs.1.Inputs.3.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.1.Inputs.0.Inputs.0.CacheSize
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: werstjrtydkm,
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Taiga1_Rewood_Trees_Mask
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Example_Fluid' file /Server/HytaleGenerator/Biomes/Examples/Example_Fluid.json: Terrain.Density.Inputs.0.CacheSize, MaterialProvider.Empty.Queue.0.BaseHeight
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Example_Prop' file /Server/HytaleGenerator/Biomes/Examples/Example_Prop.json: Terrain.Density.Inputs.0.CacheSize
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Fake3dNoise' file /Server/HytaleGenerator/Biomes/Examples/Fake3dNoise.json: Terrain.Density.Inputs.1.CacheSize, Terrain.Density.Inputs.2.Inputs.1.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.2.Inputs.1.Inputs.0.Inputs.1.CacheSize, Terrain.Density.Inputs.2.Inputs.1.Inputs.0.Inputs.2.CacheSize, Terrain.Density.Inputs.2.Inputs.1.Inputs.0.Inputs.3.CacheSize, Terrain.Density.Inputs.2.Inputs.1.Inputs.0.Inputs.4.CacheSize, Terrain.Density.Inputs.2.Inputs.1.Inputs.0.Inputs.5.CacheSize
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'CursebreakerKeyartBiome' file /Server/HytaleGenerator/Biomes/Experimental/CursebreakerKeyartBiome.json: Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.CacheSize
[2026/02/09 22:27:58 SEVERE]                           [SERR] Reallocate: 131072 to 1179648
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Example_Multi_Mixer_Horizontal' file /Server/HytaleGenerator/Biomes/Examples/Example_Multi_Mixer_Horizontal.json: Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.1.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.2.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.3.CacheSize
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Boreal1_Henges' file /Server/HytaleGenerator/Biomes/Boreal1/Boreal1_Henges.json: Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Positions.Positions.OffsetX, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Positions.Positions.OffsetY, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Positions.Positions.OffsetZ, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Positions.Positions.OffsetX, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Positions.Positions.OffsetY, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Positions.Positions.OffsetZ
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: werstjrtydkm,
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Dunes' file /Server/HytaleGenerator/Biomes/Experimental/Dunes.json: Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.1.Inputs.1.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.0.Inputs.1.Inputs.1.Inputs.1.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.1.Inputs.0.CacheSize, MaterialProvider.Solid.Queue.0.FieldFunction.CacheSize
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'SingleInstance_Test' file /Server/HytaleGenerator/Biomes/Examples/SingleInstance_Test.json: Terrain.Density.Inputs.0.Inputs.1.SingleInstance
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: River-Boulders-Mask
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Example_Multi_Mixer_Curve' file /Server/HytaleGenerator/Biomes/Examples/Example_Multi_Mixer_Curve.json: Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.1.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.2.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.1.CacheSize, Terrain.Density.Inputs.1.Inputs.0.CacheSize
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Desert1_Rivers_Cliffs
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: River-Boulders-Mask
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Arches' file /Server/HytaleGenerator/Biomes/Experimental/Arches.json: Terrain.Density.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.ReturnType.Density.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.1.Inputs.0.Inputs.0.ReturnType.Density.Inputs.0.Inputs.0.Inputs.0.CacheSize, Terrain.Density.Inputs.0.Inputs.1.Inputs.0.Inputs.2.Inputs.0.CacheSize
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'BasicForestTreeScanner' with asset id 'null
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: River-Boulders-Mask
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Basic' file /Server/HytaleGenerator/Biomes/Basic.json: Props.0.Assignments.Prop.BoxBlockType
[2026/02/09 22:27:58 SEVERE]                           [SERR] Reallocate: 131072 to 1179648
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Plains1_Deeproot' file /Server/HytaleGenerator/Biomes/Plains1/Plains1_Deeproot.json: Props.5.Positions.OffsetX, Props.5.Positions.OffsetY, Props.5.Positions.OffsetZ
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Volcanic1_Jungle' file /Server/HytaleGenerator/Biomes/Volcanic1/Volcanic1_Jungle.json: Props.1.Positions.OffsetX, Props.1.Positions.OffsetY, Props.1.Positions.OffsetZ, Props.2.Positions.OffsetX, Props.2.Positions.OffsetY, Props.2.Positions.OffsetZ, Props.3.Positions.OffsetX, Props.3.Positions.OffsetY, Props.3.Positions.OffsetZ
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: BasicForestTreeScanner
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'BasicForestTreeScanner' with asset id 'null
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: River-Boulders-Mask
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Plains1-Gorges-BaseTerrain
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Example_Mixer' file /Server/HytaleGenerator/Biomes/Examples/Example_Mixer.json: Terrain.Density.Inputs.0.CacheSize, Terrain.Density.Inputs.1.Inputs.2.Inputs.0.CacheSize
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: River-Boulders-Mask
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: River-Boulders-Mask
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: River-Boulders-Mask
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: River-Boulders-Mask
[2026/02/09 22:27:58 SEVERE]                           [SERR] Reallocate: 131072 to 1179648
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Generative_Buildings' file /Server/HytaleGenerator/Biomes/Generative/Generative_Buildings.json: Terrain.Density.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Positions.Positions.Positions.OffsetX, Terrain.Density.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Positions.Positions.Positions.OffsetY, Terrain.Density.Inputs.1.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Inputs.0.Positions.Positions.Positions.OffsetZ
[2026/02/09 22:27:58   WARN]                [HytaleGenerator] Duplicate export name for asset: Peak
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Desert1_Rocky_Trees_Dry_Scanner' with asset id 'null
[2026/02/09 22:27:58   INFO]                [HytaleGenerator] Exported Scanner asset with name 'Desert1_Rocky_Trees_Palm_Scanner' with asset id 'null
[2026/02/09 22:27:58   WARN]          [AssetStore|BiomeAsset] Unused key(s) in 'Desert1_Oasis' file /Server/HytaleGenerator/Biomes/Desert1/Desert1_Oasis.json: Props.2.Positions.Positions.OffsetX, Props.2.Positions.Positions.OffsetY, Props.2.Positions.Positions.OffsetZ, Props.3.Positions.Positions.OffsetX, Props.3.Positions.Positions.OffsetY, Props.3.Positions.Positions.OffsetZ, Props.4.Positions.Positions.OffsetX, Props.4.Positions.Positions.OffsetY, Props.4.Positions.Positions.OffsetZ, Props.5.Positions.Positions.OffsetX, Props.5.Positions.Positions.OffsetY, Props.5.Positions.Positions.OffsetZ, Props.6.Positions.Positions.OffsetX, Props.6.Positions.Positions.OffsetY, Props.6.Positions.Positions.OffsetZ
[2026/02/09 22:27:58   WARN]     [AssetStore|PrefabListAsset] Asset key 'Trees_Ash_swamp_dead' for file '/Server/PrefabList/Trees_Ash_swamp_dead.json' has incorrect format! Expected: 'Trees_Ash_Swamp_Dead'
[2026/02/09 22:27:58   WARN]     [AssetStore|PrefabListAsset] Asset key 'Trees_Ash_twisted_Giant' for file '/Server/PrefabList/Trees_Ash_twisted_Giant.json' has incorrect format! Expected: 'Trees_Ash_Twisted_Giant'
[2026/02/09 22:27:58   WARN]     [AssetStore|PrefabListAsset] Asset key 'Trees_Fir_red' for file '/Server/PrefabList/Trees_Fir_red.json' has incorrect format! Expected: 'Trees_Fir_Red'
[2026/02/09 22:27:58   WARN]     [AssetStore|PrefabListAsset] Asset key 'Trees_Ash_twisted' for file '/Server/PrefabList/Trees_Ash_twisted.json' has incorrect format! Expected: 'Trees_Ash_Twisted'
[2026/02/09 22:27:58   WARN]     [AssetStore|PrefabListAsset] Asset key 'Trees_Ash_swamp' for file '/Server/PrefabList/Trees_Ash_swamp.json' has incorrect format! Expected: 'Trees_Ash_Swamp'
[2026/02/09 22:27:58   WARN]     [AssetStore|PrefabListAsset] Asset key 'Trees_Ash_twisted_Large' for file '/Server/PrefabList/Trees_Ash_twisted_Large.json' has incorrect format! Expected: 'Trees_Ash_Twisted_Large'
[2026/02/09 22:27:58   WARN]     [AssetStore|PrefabListAsset] Asset key 'Trees_Burnt_dead' for file '/Server/PrefabList/Trees_Burnt_dead.json' has incorrect format! Expected: 'Trees_Burnt_Dead'
[2026/02/09 22:27:58   WARN]         [AssetStore|Environment] Asset key 'Env_Temple_of_Gaia' for file '/Server/Environments/Unique/Env_Temple_of_Gaia.json' has incorrect format! Expected: 'Env_Temple_Of_Gaia'
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Unused key(s) in 'FluidMaskExample' file /Server/ScriptedBrushes/Examples/FluidMaskExample.json: Description
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Unused key(s) in 'Walls-Floors' file /Server/ScriptedBrushes/Archive/Walls-Floors.json: Operations.0.Offset
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Asset key 'templeFloor' for file '/Server/ScriptedBrushes/Archive/templeFloor.json' has incorrect format! Expected: 'TempleFloor'
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Asset key 'templePillars' for file '/Server/ScriptedBrushes/Archive/templePillars.json' has incorrect format! Expected: 'TemplePillars'
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Unused key(s) in 'ReplaceWaterExample' file /Server/ScriptedBrushes/Examples/ReplaceWaterExample.json: Description
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Asset key 'moltenBall' for file '/Server/ScriptedBrushes/Archive/moltenBall.json' has incorrect format! Expected: 'MoltenBall'
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Asset key 'BoulderBrush_old' for file '/Server/ScriptedBrushes/Archive/BoulderBrush_old.json' has incorrect format! Expected: 'BoulderBrush_Old'
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Asset key 'MountainBrush_old' for file '/Server/ScriptedBrushes/Archive/MountainBrush_old.json' has incorrect format! Expected: 'MountainBrush_Old'
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Asset key 'templeRandom' for file '/Server/ScriptedBrushes/Archive/templeRandom.json' has incorrect format! Expected: 'TempleRandom'
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Asset key 'templeDestruction' for file '/Server/ScriptedBrushes/Archive/templeDestruction.json' has incorrect format! Expected: 'TempleDestruction'
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Asset key 'templeWalls' for file '/Server/ScriptedBrushes/Archive/templeWalls.json' has incorrect format! Expected: 'TempleWalls'
[2026/02/09 22:27:58   WARN]  [AssetStore|ScriptedBrushAsset] Asset key 'keepDestruction' for file '/Server/ScriptedBrushes/Archive/keepDestruction.json' has incorrect format! Expected: 'KeepDestruction'
[2026/02/09 22:27:58   WARN]               [MacroCommandBase] Could not parse default argument value for argument: 'world' on Macro Command: 'settimeandgohome'.
server.commands.errors.noSuchWorld{name=com.hypixel.hytale.protocol.StringParamValue@bf4c6e40}
server.commands.errors.noSuchWorld{name=com.hypixel.hytale.protocol.StringParamValue@bf4c6e40}
[2026/02/09 22:27:58   WARN]        [AssetStore|EntityEffect] Unused key(s) in 'Food_EffectCondition_Buff_Medium' file /Server/Entity/Effects/Food/Buff/_Deprecated/Food_EffectCondition_Buff_Medium.json: Type, EntityEffectIds, Match, Next, Failed
[2026/02/09 22:27:58   WARN]        [AssetStore|EntityEffect] Unused key(s) in 'Food_EffectCondition_Buff_Small' file /Server/Entity/Effects/Food/Buff/_Deprecated/Food_EffectCondition_Buff_Small.json: Type, EntityEffectIds, Match, Next, Failed
[2026/02/09 22:27:58   INFO]              [HytaleGenerator|P] Loaded Settings asset.
[2026/02/09 22:27:58   WARN] [AssetStore|CustomConnectedBlockTemplateAsset] Unused key(s) in 'DoorLargeConnectedBlockTemplate' file /Server/Item/CustomConnectedBlockTemplates/DoorLargeConnectedBlockTemplate.json: ConnectsToOtherTemplates
[2026/02/09 22:27:58   WARN] [AssetStore|CustomConnectedBlockTemplateAsset] Unused key(s) in 'RailsConnectedBlockTemplate' file /Server/Item/CustomConnectedBlockTemplates/RailsConnectedBlockTemplate.json: MaterialName
[2026/02/09 22:27:58   WARN]         [AssetStore|Interaction] Unused key(s) in 'Ice_Bolt_Miss' file /Server/Item/Interactions/Weapons/Staff/Ice/Ice_Bolt_Miss.json: Effects.WorldParticles
[2026/02/09 22:27:58   WARN]         [AssetStore|Interaction] Unused key(s) in 'Explode_Generic' file /Server/Item/Interactions/Explosions/Explode_Generic.json: Config.Knockback.VelocityConfig.Direction
[2026/02/09 22:27:58   WARN]         [AssetStore|Interaction] Unused key(s) in 'Weapon_Battleaxe_Primary_Downstrike_Force' file /Server/Item/Interactions/Weapons/Battleaxe/Primary/Downstrike/Weapon_Battleaxe_Primary_Downstrike_Force.json: MouseSensitivityAdjustmentTarget, MouseSensitivityAdjustmentDuration
[2026/02/09 22:27:58   WARN]         [AssetStore|Interaction] Unused key(s) in 'Weapon_Daggers_Primary_Pounce_Stab_Force' file /Server/Item/Interactions/Weapons/Daggers/Primary/Pounce/Stab/Weapon_Daggers_Primary_Pounce_Stab_Force.json: VelocityType
[2026/02/09 22:27:58   WARN]         [AssetStore|Interaction] Unused key(s) in 'Ice_Ball_Miss' file /Server/Item/Interactions/Weapons/Staff/Ice/Ice_Ball_Miss.json: Effects.WorldParticles
[2026/02/09 22:27:58   WARN]         [AssetStore|Interaction] Unused key(s) in '*Weapon_Sword_Signature_Vortexstrike_Spin_Selector_Next': Next
[2026/02/09 22:27:58   WARN]         [AssetStore|Interaction] Unused key(s) in '*Weapon_Daggers_Primary_Pounce_Stab_Selector_Next': Next
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Projectile_Config_Ice_Ball_Interactions_ProjectileMiss_Interactions_0': Effects.WorldParticles
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Projectile_Config_Scarak_Seeker_Spitball_Interactions_ProjectileHit_Interactions_0': Entity
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Projectile_Config_Ice_Bolt_Interactions_ProjectileMiss_Interactions_0': Effects.WorldParticles
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Projectile_Config_Scarak_Seeker_Spitball_Interactions_ProjectileMiss_Interactions_0': Effects.WorldParticles
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Furniture_Temple_Light_Statue'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Ingredient_Hay'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Wood_Softwood_Planks'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Furniture_Feran_Bed'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Coop_Chicken'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Gate'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Gate_Open_In'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Gate_Open_Out'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Thin'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Thick'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Corner'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Corner_Thin'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Corner_Thick'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Furniture_Crude_Bed'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Grass'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Dirt'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Dirt_Poisoned'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Mud'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Deco_Bone_Pile'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Deco_Bone_Skulls'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Gravel_Sand'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Dirt'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Clay'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Rock_Stone'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Rock_Marble'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Rock_Chalk'
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to validate asset!
Id: Tool_Hatchet_Crude
Path: /Server/Item/Items/Tool/Hatchet/Tool_Hatchet_Crude.json
Key: Recipe
Results:
        WARNING: Bench Requirement in recipe for 'Fieldcraft' should not have a delay (TimeSeconds) set!

[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to validate asset!
Id: Bench_Builders
Path: /Server/Item/Items/Bench/Bench_Builders.json
Key: Recipe
Results:
        WARNING: Bench Requirement in recipe for 'Fieldcraft' should not have a delay (TimeSeconds) set!

[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to validate asset!
Id: Furniture_Crude_Torch
Path: /Server/Item/Items/Furniture/Crude/Unique/Furniture_Crude_Torch.json
Key: Recipe
Results:
        WARNING: Bench Requirement in recipe for 'Fieldcraft' should not have a delay (TimeSeconds) set!

[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to validate asset!
Id: Bench_Campfire
Path: /Server/Item/Items/Bench/Bench_Campfire.json
Key: Recipe
Results:
        WARNING: Bench Requirement in recipe for 'Fieldcraft' should not have a delay (TimeSeconds) set!

[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to validate asset!
Id: Tool_Pickaxe_Crude
Path: /Server/Item/Items/Tool/Pickaxe/Tool_Pickaxe_Crude.json
Key: Recipe
Results:
        WARNING: Bench Requirement in recipe for 'Fieldcraft' should not have a delay (TimeSeconds) set!

[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to validate asset!
Id: Furniture_Crude_Chest_Small
Path: /Server/Item/Items/Furniture/Crude/Furniture_Crude_Chest_Small.json
Key: Recipe
Results:
        WARNING: Bench Requirement in recipe for 'Fieldcraft' should not have a delay (TimeSeconds) set!

[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to validate asset!
Id: Furniture_Crude_Bed
Path: /Server/Item/Items/Furniture/Crude/Furniture_Crude_Bed.json
Key: Recipe
Results:
        WARNING: Bench Requirement in recipe for 'Fieldcraft' should not have a delay (TimeSeconds) set!

[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to validate asset!
Id: Weapon_Sword_Crude
Path: /Server/Item/Items/Weapon/Sword/Weapon_Sword_Crude.json
Key: Recipe
Results:
        WARNING: Bench Requirement in recipe for 'Fieldcraft' should not have a delay (TimeSeconds) set!

[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Deco_Bucket (BlockType) for *Deco_Bucket_State_Filled_Mosshorn_Milk
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Deco_Tankard (BlockType) for *Deco_Tankard_State_Filled_Water
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Deco_Bucket (BlockType) for *Deco_Bucket_State_Filled_Water
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Deco_Bucket (BlockType) for *Deco_Bucket_State_Filled_Milk
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Container_Bucket (BlockType) for *Container_Bucket_State_Filled_Water
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Container_Bucket (BlockType) for *Container_Bucket_State_Filled_Mosshorn_Milk
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Deco_Mug (BlockType) for *Deco_Mug_State_Filled_Water
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Container_Bucket (BlockType) for *Container_Bucket_State_Filled_Milk
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Furniture_Temple_Light_Statue'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Ingredient_Hay'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Wood_Softwood_Planks'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Furniture_Feran_Bed'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Coop_Chicken'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Gate'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Gate_Open_In'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Gate_Open_Out'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Thin'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Thick'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Corner'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Corner_Thin'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find hitbox name 'Fence_Corner_Thick'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Furniture_Crude_Bed'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Grass'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Dirt'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Dirt_Poisoned'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Mud'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Deco_Bone_Pile'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Deco_Bone_Skulls'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Gravel_Sand'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Dirt'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Soil_Clay'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Rock_Stone'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Rock_Marble'
[2026/02/09 22:27:59   WARN]               [BlockSetModule|P] Creating block sets: Failed to find block name 'Rock_Chalk'
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Wheat_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Corn_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Lettuce_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Onion_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Carrot_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Aubergine_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Turnip_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Potato_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Pumpkin_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Tomato_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Rice_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Chilli_Item
[2026/02/09 22:27:59   WARN]                [AssetStore|Item] Failed to find inherited parent asset Template_Crop_Item (BlockType) for Plant_Crop_Cauliflower_Item
[2026/02/09 22:27:59   WARN]           [AssetStore|BlockType] Unused key(s) in '*Prototype_Geyser_State_Definitions_Off': SoundEventId
[2026/02/09 22:27:59   WARN]           [AssetStore|BlockType] Unused key(s) in '*Prototype_Geyser_State_Definitions_On': SoundEventId
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '***Teleporter_State_Definitions_Active_Interactions_Use_Interactions_0': Page.WarpNameWordList
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Teleporter_Interactions_Use_Interactions_0': Page.WarpNameWordList
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Portal_Device_Interactions_Use_Interactions_0': Page.Config.GameplayConfig
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Template_Weapon_Crossbow_InteractionVars_Guard_Bash_Interactions_1': Effects, StatModifiers
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Thorium_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Bone_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Iron_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Wood_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Cane_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Copper_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Template_Weapon_Shield_InteractionVars_Guard_Bash_Interactions_1': Effects, StatModifiers
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Onion_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Halloween_Broomstick_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Cobalt_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Doomed_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Adamantite_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Mithril_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Bo_Bamboo_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Wood_Kweebec_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Frost_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Template_Weapon_Shortbow_InteractionVars_Guard_Bash_Interactions_1': Effects, StatModifiers
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Wood_Rotten_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Crystal_Purple_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Crystal_Red_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Crystal_Fire_Trork_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Wizard_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Bronze_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Onyxium_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Crystal_Flame_InteractionVars_Fireball_Impact_2_Interactions_0': EntityStatsOnHit
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Crystal_Flame_InteractionVars_Fireball_Impact_3_Interactions_0': EntityStatsOnHit
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Shield_Copper_InteractionVars_Guard_Bash_Interactions_0': Effects, StatModifiers
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '**Weapon_Staff_Bo_Wood_InteractionVars_Staff_Cast_Summon_Charged_Interactions_0': Costs
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '***Plant_Crop_Mushroom_Glowing_Red_Interactions_Secondary_Interactions_0_Next': Effects
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '***Plant_Crop_Mushroom_Glowing_Blue_Interactions_Secondary_Interactions_0_Next': Effects
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '***Plant_Crop_Mushroom_Glowing_Violet_Interactions_Secondary_Interactions_0_Next': Effects
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '***Plant_Crop_Mushroom_Glowing_Orange_Interactions_Secondary_Interactions_0_Next': Effects
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '***Plant_Seaweed_Grass_Stack_Interactions_Secondary_Interactions_0_Next': Effects
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '***Plant_Crop_Mushroom_Glowing_Green_Interactions_Secondary_Interactions_0_Next': Effects
[2026/02/09 22:27:59   WARN]         [AssetStore|Interaction] Unused key(s) in '***Plant_Crop_Mushroom_Glowing_Purple_Interactions_Secondary_Interactions_0_Next': Effects
[2026/02/09 22:28:00   WARN]      [AssetStore|GameplayConfig] Unused key(s) in 'Default' file /Server/GameplayConfigs/Default.json: Ping
[2026/02/09 22:28:00   WARN]      [AssetStore|GameplayConfig] Unused key(s) in 'Default_Instance' file /Server/GameplayConfigs/Default_Instance.json: Death.LoseItems
[2026/02/09 22:28:00   INFO]            [AssetRegistryLoader] Took 1sec 928ms 262us 133ns to load all assets
[2026/02/09 22:28:00   INFO]                         [Hytale] Loading NPC assets phase...
[2026/02/09 22:28:00   INFO]                          [NPC|P] Starting to load NPC builders!
[2026/02/09 22:28:00   WARN]                          [NPC|P] Replacing asset 'Test_Patrol_Path' of file '/Server/NPC/Roles/_Core/Tests_Development/Test_Patrol_Path.json' with other file '/Server/NPC/Roles/_Core/Tests/Paths/Test_Patrol_Path.json'
[2026/02/09 22:28:01   INFO]                          [NPC|P] Validating loaded NPC configurations...
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Eat does not exist for model Trillodon!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Curious does not exist for model Trillodon!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation GreetAnimation does not exist for model Trillodon!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Eat does not exist for model Spark_Living!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Curious does not exist for model Spark_Living!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation GreetAnimation does not exist for model Spark_Living!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation GreetAnimation does not exist for model Tortoise!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Eat does not exist for model Lizard_Sand!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Curious does not exist for model Lizard_Sand!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation GreetAnimation does not exist for model Lizard_Sand!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Wave does not exist for model Temple_Mithril_Guard!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Rally does not exist for model Outlander_Sorcerer!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Alerted does not exist for model Scarak_Broodmother!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Leap does not exist for model Goblin_Duke_Large!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Sleep does not exist for model Slug_Magma!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Alerted does not exist for model Slug_Magma!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Laydown does not exist for model Slug_Magma!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Wake does not exist for model Slug_Magma!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Eat does not exist for model Hatworm!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Curious does not exist for model Hatworm!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation GreetAnimation does not exist for model Hatworm!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Leap does not exist for model Goblin_Duke!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Alerted does not exist for model Kweebec_Rootling!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Sleep does not exist for model Tuluk_Fisherman!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Alerted does not exist for model Tuluk_Fisherman!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Laydown does not exist for model Tuluk_Fisherman!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Wake does not exist for model Tuluk_Fisherman!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Alerted does not exist for model Scarak_Broodmother!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Wave does not exist for model Frog_Blue!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Wave does not exist for model Frog_Orange!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Alerted does not exist for model Scarak_Broodmother!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Leap does not exist for model Goblin_Duke!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Sleep does not exist for model Wraith_Lantern!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Alerted does not exist for model Wraith_Lantern!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Laydown does not exist for model Wraith_Lantern!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Wake does not exist for model Wraith_Lantern!
[2026/02/09 22:28:01   WARN]                          [NPC|P] Animation Rally does not exist for model Outlander_Priest!
[2026/02/09 22:28:01   INFO]                          [NPC|P] Validation complete.
[2026/02/09 22:28:01   INFO]                          [NPC|P] Loaded 897 NPC configurations, Test: 243, Component: 143, Abstract: 51, Variant: 418, Generic: 44
[2026/02/09 22:28:01   INFO]                         [Hytale] Loading NPC assets phase completed! Boot time 7sec 280ms 244us 80ns, Took 1sec 362ms 980us 133ns
[2026/02/09 22:28:01   INFO]                         [Hytale] Validating Spawn assets phase...
[2026/02/09 22:28:01   INFO]                         [Hytale] Spawn assets validation phase completed! Boot time 7sec 281ms 482us 209ns, Took 1ms 82us 469ns
[2026/02/09 22:28:01   INFO]                   [I18nModule|P] Loaded 7870 entries for 'en-US' from /Server/Languages
[2026/02/09 22:28:01   INFO]                   [I18nModule|P] Loaded 51 entries from /Server/Languages/fallback.lang
[2026/02/09 22:28:01   INFO]                   [HytaleServer] Starting plugin manager...
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:WorldLocationCondition
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:ServerManager
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:SprintForce
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:MigrationModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:AssetModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:ConsoleModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:TimeModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:CollisionModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:DebugPlugin
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:SplitVelocity
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Model
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:CrouchSlide
[2026/02/09 22:28:01   WARN]   [io.netty.bootstrap.Bootstrap] Unknown channel option 'IP_DONTFRAGMENT' for channel '[id: 0x8414d618]' of type 'class io.netty.channel.socket.nio.NioDatagramChannel'
[2026/02/09 22:28:01   INFO]                [ServerManager|P] Listening on /[0:0:0:0:0:0:0:0]:5520 and took 2ms 228us 682ns
[2026/02/09 22:28:01   WARN]   [io.netty.bootstrap.Bootstrap] Unknown channel option 'IP_DONTFRAGMENT' for channel '[id: 0x9748cf8a]' of type 'class io.netty.channel.socket.nio.NioDatagramChannel'
[2026/02/09 22:28:01   INFO]                [ServerManager|P] Listening on /0.0.0.0:5520 and took 573us 681ns
[2026/02/09 22:28:01   WARN]   [io.netty.bootstrap.Bootstrap] Unknown channel option 'IP_DONTFRAGMENT' for channel '[id: 0x24df94fc]' of type 'class io.netty.channel.socket.nio.NioDatagramChannel'
[2026/02/09 22:28:01   INFO]                [ServerManager|P] Listening on /[0:0:0:0:0:0:0:1]:5520 and took 477us 427ns
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Universe
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:TagSet
[2026/02/09 22:28:01   INFO]                   [UpdateModule] Update checker enabled (interval: 3600s)
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:UpdateModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:AccessControlModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:CommandMacro
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:SafetyRoll
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:HytaleGenerator
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:ItemModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:CommonAssetModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:CosmeticsModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:I18nModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:LegacyModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:LANDiscovery
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Mantling
[2026/02/09 22:28:01   INFO]                  [World|default] Loading world 'default' with generator type: 'HytaleWorldGenProvider{name='Default', path='null'}' and chunk storage: 'DefaultChunkStorageProvider{DEFAULT=IndexedStorageChunkStorageProvider{}}'...
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:PermissionsModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Deployables
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:BlockSetModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:FlyCameraModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:EntityModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:BlockTick
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:BlockHealthModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:InteractionModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:ServerPlayerListModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:ConnectedBlocksModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:BlockTypeModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:BlockModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Weather
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Reputation
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Parkour
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:ProjectileModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Teleport
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:WorldGen
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:BlockStateModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:AssetEditor
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Ambience
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Teleporter
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:BlockPhysics
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:BuilderTools
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Farming
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Fluid
[2026/02/09 22:28:01   INFO]                  [World|default] Added world 'default' - Seed: 1770676081481, GameTime: 0001-01-01T05:30:00Z
[2026/02/09 22:28:01   INFO]                [BarterShopState] No saved barter shop state found, starting fresh
[2026/02/09 22:28:01   INFO]                         [Shop|P] Barter shop state initialized
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Shop
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Crafting
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:SingleplayerModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:ShopReputation
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:EntityStatsModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:BlockSpawner
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:PrefabSpawnerModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Instances
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Objectives
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Path
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:EntityUIModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Stash
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:StaminaModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:ObjectiveShop
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:ObjectiveReputation
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:CreativeHub
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:DamageModule
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Camera
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:NPC
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Mounts
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Flock
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:NPCEditor
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Memories
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:NPCShop
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Beds
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Portals
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:NPCCombatActionEvaluator
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:NPCReputation
[2026/02/09 22:28:01   INFO]                     [Spawning|P] Successfully set up 96 world spawn configurations
[2026/02/09 22:28:01   INFO]                     [Spawning|P] Successfully set up 75 beacon spawn configurations
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:Spawning
[2026/02/09 22:28:01   INFO]                  [PluginManager] Enabled plugin Hytale:NPCObjectives
[2026/02/09 22:28:01   INFO]                   [HytaleServer] Plugin manager started! Startup time so far: 7sec 369ms 969us 789ns
[2026/02/09 22:28:01   INFO]                   [HytaleServer] Getting Hytale Universe ready...
[2026/02/09 22:28:01   INFO]                 [WorldGenerator] Set prefab-store to: ASSETS
[2026/02/09 22:28:02   INFO]                 [WorldGenerator] Initialized ChunkGenerator-0 executor
[2026/02/09 22:28:02   INFO]                 [WorldGenerator] Found location for unique zone 'Zone1_Spawn' -> Position: {1440, 419}, Score: 86.63%, Time: 6ms
[2026/02/09 22:28:02   INFO]                 [WorldGenerator] Found location for unique zone 'Zone1_Temple' -> Position: {1533, 188}, Score: 84.21%, Time: 0ms
[2026/02/09 22:28:02   INFO]                [World|default|M] Initializing world map generator: com.hypixel.hytale.server.worldgen.map.GeneratorChunkWorldMap@7b7b65f1
[2026/02/09 22:28:02   INFO]                [World|default|M] Generating Points of Interest...
[2026/02/09 22:28:02   INFO]                [World|default|M] Finished Generating Points of Interest!
[2026/02/09 22:28:02   INFO]                     [Teleport|P] Loaded 0 warps (No warps.json found)
[2026/02/09 22:28:02   INFO]                   [HytaleServer] Universe ready!
[2026/02/09 22:28:02   INFO]                  [AssetModule|P] Total Loaded Assets: Interaction: 7186, RootInteraction: 5376, BlockType: 3953, Item: 3005, CraftingRecipe: 1643, ParticleSpawner: 1584, SoundEvent: 1161, ItemDropList: 728, ParticleSystem: 535, ModelAsset: 434, SpawnMarker: 243, BlockBoundingBoxes: 234, Condition: 228, ItemPlayerAnimations: 183, EntityEffect: 175, AmbienceFX: 167, TagPattern: 126, ResourceType: 124, Environment: 117, AssignmentsAsset: 111, ProjectileConfig: 111, WorldNPCSpawn: 96, AudioCategory: 94, CombatActionOption: 87, Projectile: 86, Weather: 86, PrefabListAsset: 77, BeaconNPCSpawn: 75, NPCGroup: 71, BiomeAsset: 69, Trail: 59, FlockAsset: 58, BlockSet: 56, BlockSoundSet: 53, CameraEffect: 49, CameraShake: 49, BalanceAsset: 48, BlockSpawnerTable: 46, BlockGroup: 43, ScriptedBrushAsset: 38, ItemSoundSet: 36, ModelVFX: 33, BlockParticleSet: 30, AttitudeGroup: 27, ReverbEffect: 22, ItemToolSpec: 17, Fluid: 15, DamageCause: 15, WorldStructureAsset: 14, EntityStatType: 13, ViewBobbing: 12, BlockTypeListAsset: 12, ResponseCurve: 12, ObjectiveAsset: 12, ItemQuality: 12, CustomConnectedBlockTemplateAsset: 11, BlockMigration: 11, DensityAsset: 9, MacroCommandBuilder: 8, GameplayConfig: 5, FluidFX: 5, PortalType: 5, BlockBreakingDecal: 4, ObjectiveLocationMarkerAsset: 4, ItemCategory: 4, GrowthModifierAsset: 4, SpawnSuppression: 3, UnarmedInteractions: 3, EqualizerEffect: 3, MovementConfig: 3, ItemReticleConfig: 3, ObjectiveLineAsset: 2, BarterShopAsset: 2, SoundSet: 2, HitboxCollisionConfig: 2, RepulsionConfig: 2, GameModeType: 2, EntityUIComponent: 2, SettingsAsset: 1, ItemAttitudeGroup: 1, FarmingCoopAsset: 1, WordList: 1, ReachLocationMarkerAsset: 1, FieldcraftCategory: 1, PrefabEditorCreationSettings: 1, BuilderToolItemReferenceAsset: 1, ShopAsset: 0, ReputationRank: 0, ReputationGroup: 0, BlockMaskAsset: 0, DeployableSpawner: 0
[2026/02/09 22:28:02   INFO]                   [HytaleServer] ===============================================================================================
[2026/02/09 22:28:02   INFO]                   [HytaleServer]          Hytale Server Booted! [Multiplayer, Fresh Universe] took 8sec 492ms 465us 356ns
[2026/02/09 22:28:02   INFO]                   [HytaleServer] ===============================================================================================
[2026/02/09 22:28:02   WARN]                   [HytaleServer] No server tokens configured. Use /auth login to authenticate.
> /auth login device
[2026/02/09 22:28:30   INFO]                 [CommandManager] Console executed command: auth login device
Starting OAuth2 device flow. Check console for verification URL.
> [2026/02/09 22:28:30   INFO]                [AbstractCommand] ===================================================================
[2026/02/09 22:28:30   INFO]                [AbstractCommand] DEVICE AUTHORIZATION
[2026/02/09 22:28:30   INFO]                [AbstractCommand] ===================================================================
[2026/02/09 22:28:30   INFO]                [AbstractCommand] Visit: https://oauth.accounts.hytale.com/oauth2/device/verify
[2026/02/09 22:28:30   INFO]                [AbstractCommand] Enter code: MQrrJv7R
[2026/02/09 22:28:30   INFO]                [AbstractCommand] Or visit: https://oauth.accounts.hytale.com/oauth2/device/verify?user_code=MQrrJv7R
[2026/02/09 22:28:30   INFO]                [AbstractCommand] ===================================================================
[2026/02/09 22:28:30   INFO]                [AbstractCommand] Waiting for authorization (expires in 600 seconds)...
[2026/02/09 22:29:01   INFO]           [SessionServiceClient] Session Service client initialized for: https://sessions.hytale.com
[2026/02/09 22:29:01   INFO]           [SessionServiceClient] Fetching game profiles...
[2026/02/09 22:29:01   INFO]           [SessionServiceClient] Found 1 game profile(s)
[2026/02/09 22:29:01   INFO]              [ServerAuthManager] Auto-selected profile: HubTou (b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:29:01   INFO]           [SessionServiceClient] Creating game session...
[2026/02/09 22:29:01   INFO]           [SessionServiceClient] Successfully created game session
[2026/02/09 22:29:01   INFO]              [ServerAuthManager] Token refresh scheduled in 3300 seconds
[2026/02/09 22:29:01   INFO]              [ServerAuthManager] Authentication successful! Mode: OAUTH_DEVICE
Authentication successful! Use '/auth status' to view details.
WARNING: Credentials stored in memory only - they will be lost on restart!
To persist credentials, run: /auth persistence <type>
Available types: Memory, Encrypted
[2026/02/09 22:29:01   INFO]                  [UpdateService] Found version: 2026.02.06-aa1b071c2
/auth status
[2026/02/09 22:29:31   INFO]                 [CommandManager] Console executed command: auth status
=== Server Authentication Status ===
Connection Auth: Authenticated (mTLS + JWT)
Token Source: OAuth Device
Profile: HubTou (b0c9bca4-3c95-4b84-9ebe-05605fd90802)
Session Token: Present
Identity Token: Present
Expiry: 00:59:30 remaining
Certificate: ugjfiRgQ6kD-2Rb2...
```

It works, the server is launched!

Now let's see if I can connect into it? (it didn't work with netty 4.2.10)

```
> [2026/02/09 22:30:34   INFO]                  [QUICTransport] Received connection from QuicConnectionAddress{connId=} (/MY_IP_ADDRESS:2168) to QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/0.0.0.0:5520)
[2026/02/09 22:30:34   INFO]                         [Hytale] Received stream QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0) to QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/0.0.0.0:5520, streamId=0)
[2026/02/09 22:30:34 FINEST]                    [LoginTiming] [{Initial(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0))}] Entering stage 'initial'
[2026/02/09 22:30:34   FINE]                    [LoginTiming] [{Initial(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0))}] Registered took 431us 952ns
[2026/02/09 22:30:34   FINE]                    [LoginTiming] [{Initial(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0))}] Connect took 148ms 542us 459ns
[2026/02/09 22:30:34   INFO]                         [Hytale] Starting authenticated flow for HubTou (b0c9bca4-3c95-4b84-9ebe-05605fd90802) from QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)
[2026/02/09 22:30:34   INFO]           [SessionServiceClient] Session Service client initialized for: https://sessions.hytale.com
[2026/02/09 22:30:34   INFO]           [SessionServiceClient] Successfully fetched JWKS with 1 keys
[2026/02/09 22:30:34   INFO]                   [JWTValidator] JWKS loaded with 1 keys (cached permanently)
[2026/02/09 22:30:34   INFO]                   [JWTValidator] Identity token validated successfully for user HubTou (UUID: b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:30:34   INFO]               [HandshakeHandler] Identity token validated for HubTou (UUID: b0c9bca4-3c95-4b84-9ebe-05605fd90802, scope: hytale:client) from QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0), requesting auth grant
[2026/02/09 22:30:34 FINEST]                    [LoginTiming] [{Authenticating(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), authHandlerSupplier=com.hypixel.hytale.server.core.io.handlers.InitialPacketHandler$$Lambda/0x0000000077efdec0@1ffe72c1}] Entering stage 'auth:grant' took 239ms 740us 292ns
[2026/02/09 22:30:34   INFO]           [SessionServiceClient] Requesting authorization grant with identity token, aud='6c3590f0-36be-4bcd-8cbd-d2f7aa271dd8'
[2026/02/09 22:30:34   INFO]           [SessionServiceClient] Successfully obtained authorization grant
[2026/02/09 22:30:34   INFO]               [HandshakeHandler] Sending AuthGrant to QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0) (with server identity: true)
[2026/02/09 22:30:34 FINEST]                    [LoginTiming] [{Authenticating(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), authHandlerSupplier=com.hypixel.hytale.server.core.io.handlers.InitialPacketHandler$$Lambda/0x0000000077efdec0@1ffe72c1}] Entering stage 'auth:token' took 126ms 173us 666ns
[2026/02/09 22:30:35   INFO]               [HandshakeHandler] Received AuthToken from QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0), validating JWT (mTLS cert present: true, server auth grant: true)
[2026/02/09 22:30:35   INFO]                [CertificateUtil] Certificate binding validated successfully
[2026/02/09 22:30:35   INFO]                   [JWTValidator] JWT validated successfully for user HubTou (UUID: b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:30:35 FINEST]                    [LoginTiming] [{Authenticating(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), authHandlerSupplier=com.hypixel.hytale.server.core.io.handlers.InitialPacketHandler$$Lambda/0x0000000077efdec0@1ffe72c1}] Entering stage 'auth:server-exchange' took 388ms 986us 42ns
[2026/02/09 22:30:35   INFO]           [SessionServiceClient] Exchanging authorization grant for access token
[2026/02/09 22:30:35   INFO]           [SessionServiceClient] Successfully obtained access token
[2026/02/09 22:30:35   INFO]               [HandshakeHandler] Sending ServerAuthToken to QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0) (with password challenge: false)
[2026/02/09 22:30:35   INFO]               [HandshakeHandler] Mutual authentication complete for HubTou (b0c9bca4-3c95-4b84-9ebe-05605fd90802) from QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)
[2026/02/09 22:30:35   FINE]                    [LoginTiming] [{Authenticating(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), authHandlerSupplier=com.hypixel.hytale.server.core.io.handlers.InitialPacketHandler$$Lambda/0x0000000077efdec0@1ffe72c1}] Authenticated took 119ms 194us 752ns
[2026/02/09 22:30:35   INFO]          [PasswordPacketHandler] Connection complete for HubTou (b0c9bca4-3c95-4b84-9ebe-05605fd90802), transitioning to setup
[2026/02/09 22:30:35 FINEST]                    [LoginTiming] [{Setup(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), HubTou, b0c9bca4-3c95-4b84-9ebe-05605fd90802, SECURE}] Entering stage 'setup:world-settings' took 1ms 309us 8ns
[2026/02/09 22:30:35   FINE]                    [LoginTiming] [{Setup(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), HubTou, b0c9bca4-3c95-4b84-9ebe-05605fd90802, SECURE}] Load Player Config took 1ms 90us 39ns
[2026/02/09 22:30:35 FINEST]                    [LoginTiming] [{Setup(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), HubTou, b0c9bca4-3c95-4b84-9ebe-05605fd90802, SECURE}] Entering stage 'setup:assets-request' took 68ms 194us 423ns
[2026/02/09 22:30:35   FINE]                    [LoginTiming] [{Setup(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), HubTou, b0c9bca4-3c95-4b84-9ebe-05605fd90802, SECURE}] Request Assets took 525ms 895us 831ns
[2026/02/09 22:30:35 FINEST]                    [LoginTiming] [{Setup(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), HubTou, b0c9bca4-3c95-4b84-9ebe-05605fd90802, SECURE}] Entering stage 'setup:send-assets' took 1ms 152us 126ns
[2026/02/09 22:30:35   FINE]                    [LoginTiming] [{Setup(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), HubTou, b0c9bca4-3c95-4b84-9ebe-05605fd90802, SECURE}] Send Common Assets took 12ms 64us 463ns
[2026/02/09 22:30:36   WARN]                         [Hytale] Missing interaction Effect
[2026/02/09 22:30:36   FINE]                    [LoginTiming] [{Setup(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), HubTou, b0c9bca4-3c95-4b84-9ebe-05605fd90802, SECURE}] Send Config Assets took 351ms 107us 601ns
[2026/02/09 22:30:37   FINE]                    [LoginTiming] [{Setup(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), HubTou, b0c9bca4-3c95-4b84-9ebe-05605fd90802, SECURE}] Player Options took 871ms 897us 866ns
[2026/02/09 22:30:37   INFO]                     [Universe|P] Adding player 'HubTou (b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:30:37 FINEST]                    [LoginTiming] [{Setup(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), HubTou, b0c9bca4-3c95-4b84-9ebe-05605fd90802, SECURE}] Load Player Config took 13ms 816us 146ns
[2026/02/09 22:30:37 FINEST]                    [LoginTiming] [{Playing(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), b0c9bca4-3c95-4b84-9ebe-05605fd90802, HubTou}] Processed Referral took 1ms 604us 616ns
[2026/02/09 22:30:37   WARN]                         [Hytale] {Playing(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), b0c9bca4-3c95-4b84-9ebe-05605fd90802, HubTou} Added future for ClientReady packet?
[2026/02/09 22:30:37   INFO]                  [World|default] Adding player 'HubTou' to world 'default' at location null (b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:30:37   INFO]                         [Hytale] {Playing(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), b0c9bca4-3c95-4b84-9ebe-05605fd90802, HubTou}: Sent com.hypixel.hytale.protocol.packets.player.JoinWorld@4d51b3b7
[2026/02/09 22:30:37 FINEST]                    [LoginTiming] [{Playing(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), b0c9bca4-3c95-4b84-9ebe-05605fd90802, HubTou}] Entering stage 'setup:add-to-universe' took 10ms 400us 158ns
[2026/02/09 22:30:37   WARN]                         [Hytale] {Playing(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), b0c9bca4-3c95-4b84-9ebe-05605fd90802, HubTou}: Received com.hypixel.hytale.protocol.packets.player.ClientReady@9da7
[2026/02/09 22:30:37 SEVERE]                     [ChunkStore] Took too long to pre-load process chunk: 35ms 511us 531ns > TICK_STEP, Has GC Run: true, WorldChunk{x=44, z=13, flags=00000000000000000000000000000100}
[2026/02/09 22:30:37   INFO]                         [Entity] Assigning default gamemode Adventure to player!
[2026/02/09 22:30:37   INFO]                  [World|default] Player 'HubTou' joined world 'default' at location Vector3d{x=1421.5, y=122.10000002384186, z=418.5} (b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:30:37 FINEST]                    [LoginTiming] [{Playing(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), b0c9bca4-3c95-4b84-9ebe-05605fd90802, HubTou}] Add to World took 566ms 41us 560ns
[2026/02/09 22:30:37   FINE]                    [LoginTiming] [{Playing(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), b0c9bca4-3c95-4b84-9ebe-05605fd90802, HubTou}] Add To Universe took 73us 212ns
[2026/02/09 22:30:37   INFO]                [WorldMapTracker] Started Generating Map!
[2026/02/09 22:30:37   WARN]                         [Entity] getPositionComponent called async [CONTEXT ratelimit_period="5 MINUTES" ]
java.lang.Throwable
        at com.hypixel.hytale.server.core.entity.Entity.getTransformComponent(Entity.java:278)
        at com.hypixel.hytale.server.core.universe.world.WorldMapTracker.tick(WorldMapTracker.java:138)
        at com.hypixel.hytale.server.core.universe.world.worldmap.WorldMapManager.tick(WorldMapManager.java:148)
        at com.hypixel.hytale.server.core.util.thread.TickingThread.run(TickingThread.java:89)
        at java.base/java.lang.Thread.run(Thread.java:1474)

[2026/02/09 22:30:37   WARN]                  [World|default] Task took 66ms 61us 630ns ns: java.util.concurrent.CompletableFuture$UniCompose@6534c7ec
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 36ms 390us 544ns > TICK_STEP, Has GC Run: true, WorldChunk{x=43, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 47ms 284us 107ns > TICK_STEP, WorldChunk{x=44, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 45ms 924us 657ns > TICK_STEP, WorldChunk{x=45, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 44ms 758us 848ns > TICK_STEP, WorldChunk{x=46, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 44ms 710us 719ns > TICK_STEP, WorldChunk{x=43, z=13, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 51ms 991us 621ns > TICK_STEP, WorldChunk{x=43, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 114ms 112us 535ns > TICK_STEP, WorldChunk{x=44, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 114ms 93us 508ns > TICK_STEP, WorldChunk{x=45, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 112ms 337us 177ns > TICK_STEP, WorldChunk{x=43, z=13, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 118ms 514us 892ns > TICK_STEP, WorldChunk{x=46, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 87ms 961us 981ns > TICK_STEP, WorldChunk{x=43, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:38 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 35ms 424us 821ns > TICK_STEP, WorldChunk{x=46, z=13, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39   WARN]                     [Spawning|P] Marker 7634de56-8efd-3f96-a39d-905ee6d390a3 at Vector3d{x=1420.9767379760742, y=36.0, z=474.9926471710205} removed due to repeated spawning fails of Skeleton_Incandescent_Mage with reason: TOO_HIGH
[2026/02/09 22:30:39 SEVERE]                     [ChunkStore] Took too long to pre-load process chunk: 39ms 844us 262ns > TICK_STEP, Has GC Run: false, WorldChunk{x=46, z=15, flags=00000000000000000000000000000100}
[2026/02/09 22:30:39   WARN]                     [Spawning|P] Marker b2269589-3ba9-313d-a692-3fd6a9007926 at Vector3d{x=1475.3093662261963, y=34.0, z=419.65530014038086} removed due to repeated spawning fails of Skeleton_Incandescent_Head with reason: TOO_HIGH
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 62ms 506us 882ns > TICK_STEP, WorldChunk{x=42, z=13, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 70ms 16us 987ns > TICK_STEP, WorldChunk{x=42, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 71ms 849us 597ns > TICK_STEP, WorldChunk{x=43, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 56ms 555us 781ns > TICK_STEP, WorldChunk{x=45, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 60ms 818us 917ns > TICK_STEP, WorldChunk{x=42, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 45ms 973us 462ns > TICK_STEP, WorldChunk{x=43, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 59ms 160us 919ns > TICK_STEP, WorldChunk{x=44, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 96ms 212us 452ns > TICK_STEP, WorldChunk{x=42, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 54ms 644us 882ns > TICK_STEP, WorldChunk{x=46, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 40ms 34us 165ns > TICK_STEP, WorldChunk{x=42, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 111ms 952us 504ns > TICK_STEP, WorldChunk{x=45, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 99ms 751us 303ns > TICK_STEP, WorldChunk{x=43, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39   WARN]                  [World|default] Task took 107ms 503us 530ns ns: java.util.concurrent.CompletableFuture$UniCompose@3e267a4a
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 117ms 596us 207ns > TICK_STEP, WorldChunk{x=42, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 113ms 172us 236ns > TICK_STEP, WorldChunk{x=44, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 111ms 608us 252ns > TICK_STEP, WorldChunk{x=42, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 99ms 537us 739ns > TICK_STEP, WorldChunk{x=42, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 109ms 742us 115ns > TICK_STEP, WorldChunk{x=46, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]                     [ChunkStore] Took too long to pre-load process chunk: 42ms 250us 147ns > TICK_STEP, Has GC Run: false, WorldChunk{x=47, z=13, flags=00000000000000000000000000000100}
[2026/02/09 22:30:39   WARN]                  [World|default] Task took 69ms 542us 497ns ns: java.util.concurrent.CompletableFuture$UniCompose@625e70f1
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 45ms 37us 693ns > TICK_STEP, WorldChunk{x=47, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE]                  [World|default] Took too long to run pre-load process hook for chunk: 49ms 89us 264ns > TICK_STEP, WorldChunk{x=47, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 50ms 521us 137ns > TICK_STEP, WorldChunk{x=47, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 45ms 747us 902ns > TICK_STEP, WorldChunk{x=45, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 44ms 769us 621ns > TICK_STEP, WorldChunk{x=44, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 60ms 384us 79ns > TICK_STEP, WorldChunk{x=47, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 117ms 146us 776ns > TICK_STEP, WorldChunk{x=47, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 121ms 680us 241ns > TICK_STEP, WorldChunk{x=47, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 127ms 605us 374ns > TICK_STEP, WorldChunk{x=45, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 127ms 697us 554ns > TICK_STEP, WorldChunk{x=44, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 126ms 709us 337ns > TICK_STEP, WorldChunk{x=47, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 122ms 936us 400ns > TICK_STEP, WorldChunk{x=43, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 113ms 589us 325ns > TICK_STEP, WorldChunk{x=41, z=13, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 96ms 881us 262ns > TICK_STEP, WorldChunk{x=41, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39   WARN] [World|default] Task took 53ms 429us 634ns ns: java.util.concurrent.CompletableFuture$AsyncSupply@598ed569
[2026/02/09 22:30:39 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 87ms 150us 862ns > TICK_STEP, WorldChunk{x=41, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:39 SEVERE]    [ChunkStore] Took too long to pre-load process chunk: 41ms 844us 869ns > TICK_STEP, Has GC Run: false, WorldChunk{x=41, z=12, flags=00000000000000000000000000000100}
[2026/02/09 22:30:40   WARN] [World|default] Task took 62ms 915us 595ns ns: java.util.concurrent.CompletableFuture$AsyncSupply@73f3bbb1
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 48ms 96us 968ns > TICK_STEP, WorldChunk{x=43, z=10, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 52ms 893us 360ns > TICK_STEP, WorldChunk{x=45, z=10, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40   WARN] [World|default] Task took 49ms 737us 809ns ns: java.util.concurrent.CompletableFuture$AsyncSupply@2b1c70f4
[2026/02/09 22:30:40   WARN]    [Spawning|P] Marker d173130e-c07f-36fe-829b-b392506a7733 at Vector3d{x=1363.8570098876953, y=37.0, z=367.02877044677734} removed due to repeated spawning fails of Skeleton_Incandescent_Fighter with reason: NO_ROOM
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 40ms 237us 938ns > TICK_STEP, Has GC Run: true, WorldChunk{x=41, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 60ms 186us 830ns > TICK_STEP, WorldChunk{x=41, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 71ms 994us 610ns > TICK_STEP, WorldChunk{x=42, z=10, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40   WARN] [World|default] Task took 34ms 321us 89ns ns: java.util.concurrent.CompletableFuture$AsyncSupply@7397e93e
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 78ms 639us 421ns > TICK_STEP, WorldChunk{x=47, z=10, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 67ms 951us 107ns > TICK_STEP, WorldChunk{x=41, z=10, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 62ms 578us 775ns > TICK_STEP, WorldChunk{x=48, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 67ms 185us 366ns > TICK_STEP, WorldChunk{x=48, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 47ms 344us 438ns > TICK_STEP, WorldChunk{x=47, z=17, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE]    [ChunkStore] Took too long to pre-load process chunk: 40ms 445us 483ns > TICK_STEP, Has GC Run: false, WorldChunk{x=44, z=17, flags=00000000000000000000000000000100}
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 46ms 924us 17ns > TICK_STEP, WorldChunk{x=45, z=17, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 48ms 71us 727ns > TICK_STEP, WorldChunk{x=48, z=17, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 73ms 128us 823ns > TICK_STEP, WorldChunk{x=43, z=17, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 45ms 588us 98ns > TICK_STEP, WorldChunk{x=40, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 67ms 409us 193ns > TICK_STEP, WorldChunk{x=41, z=17, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 67ms 996us 921ns > TICK_STEP, WorldChunk{x=40, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:40 SEVERE]    [ChunkStore] Took too long to pre-load process chunk: 35ms 235us 272ns > TICK_STEP, Has GC Run: false, WorldChunk{x=40, z=14, flags=00000000000000000000000000000100}
[2026/02/09 22:30:41   WARN] [World|default] Task took 36ms 373us 161ns ns: java.util.concurrent.CompletableFuture$AsyncSupply@2c793f67
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 54ms 754us 70ns > TICK_STEP, WorldChunk{x=40, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 55ms 540us 253ns > TICK_STEP, WorldChunk{x=40, z=13, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 36ms 371us 273ns > TICK_STEP, WorldChunk{x=40, z=10, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 58ms 957us 637ns > TICK_STEP, WorldChunk{x=42, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 57ms 515us 954ns > TICK_STEP, WorldChunk{x=40, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 55ms 314us 157ns > TICK_STEP, WorldChunk{x=41, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 36ms 94us 165ns > TICK_STEP, WorldChunk{x=40, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41   WARN]        [Hytale] {Playing(QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0)), b0c9bca4-3c95-4b84-9ebe-05605fd90802, HubTou}: Received com.hypixel.hytale.protocol.packets.player.ClientReady@9da1
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 148ms 643us 410ns > TICK_STEP, Has GC Run: true, WorldChunk{x=40, z=11, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 151ms 354us 548ns > TICK_STEP, WorldChunk{x=40, z=13, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 156ms 345us 140ns > TICK_STEP, WorldChunk{x=42, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 160ms 930us 228ns > TICK_STEP, WorldChunk{x=40, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 161ms 695us 835ns > TICK_STEP, WorldChunk{x=41, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 157ms 809us 324ns > TICK_STEP, WorldChunk{x=40, z=12, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41   WARN] [World|default] Task took 38ms 570us 57ns ns: java.util.concurrent.CompletableFuture$AsyncSupply@29e5d076
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 93ms 794us 691ns > TICK_STEP, WorldChunk{x=44, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 120ms 981us 744ns > TICK_STEP, WorldChunk{x=47, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 92ms 243us 293ns > TICK_STEP, WorldChunk{x=43, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41   WARN]    [Spawning|P] Marker bd46e7e8-e499-3c94-b8bf-16116196d983 at Vector3d{x=1411.3136318481445, y=59.0, z=531.1766909759522} removed due to repeated spawning fails of Goblin_Thief with reason: TOO_HIGH
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 61ms 900us 46ns > TICK_STEP, WorldChunk{x=48, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE]    [ChunkStore] Took too long to pre-load process chunk: 38ms 773us 843ns > TICK_STEP, Has GC Run: false, WorldChunk{x=46, z=9, flags=00000000000000000000000000000100}
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 39ms 393us 768ns > TICK_STEP, WorldChunk{x=49, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 40ms 458us 430ns > TICK_STEP, WorldChunk{x=49, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 40ms 379us 828ns > TICK_STEP, WorldChunk{x=48, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 40ms 741us 301ns > TICK_STEP, WorldChunk{x=47, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 38ms 462us 550ns > TICK_STEP, WorldChunk{x=49, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 95ms 453us 38ns > TICK_STEP, WorldChunk{x=49, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 114ms 504us 68ns > TICK_STEP, WorldChunk{x=49, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 123ms 74us 249ns > TICK_STEP, WorldChunk{x=49, z=14, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 115ms 404us 168ns > TICK_STEP, WorldChunk{x=48, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 115ms 969us 116ns > TICK_STEP, WorldChunk{x=49, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 151ms 577us 630ns > TICK_STEP, WorldChunk{x=49, z=17, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 144ms 462us 60ns > TICK_STEP, Has GC Run: true, WorldChunk{x=47, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 151ms 129us 924ns > TICK_STEP, WorldChunk{x=46, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:41 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 74ms 200us 204ns > TICK_STEP, WorldChunk{x=45, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:42 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 40ms 963us 95ns > TICK_STEP, WorldChunk{x=41, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:42   WARN] [World|default] Task took 68ms 717us 389ns ns: java.util.concurrent.CompletableFuture$AsyncSupply@5dbac116
[2026/02/09 22:30:42 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 67ms 866us 784ns > TICK_STEP, WorldChunk{x=44, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:42 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 59ms 185us 140ns > TICK_STEP, WorldChunk{x=40, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:42 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 36ms 26us 999ns > TICK_STEP, WorldChunk{x=39, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:42   WARN]    [Spawning|P] Marker eef2a9f8-ad63-37fd-9f86-1176402680b8 at Vector3d{x=1305.1457061767578, y=41.099143981933594, z=434.361328125} removed due to repeated spawning fails of Skeleton_Incandescent_Mage with reason: TOO_HIGH
[2026/02/09 22:30:42   WARN]    [Spawning|P] Marker 438f660c-d29e-3f68-8640-29a5238f610e at Vector3d{x=1357.0963678359985, y=31.0, z=521.9834213256836} removed due to repeated spawning fails of Skeleton_Incandescent_Head with reason: NO_ROOM
[2026/02/09 22:30:42   WARN]    [Spawning|P] Marker 2fa78e5b-421f-3b5c-bacc-9cced7c0ce6f at Vector3d{x=1374.8570098876953, y=37.0, z=521.0287704467773} removed due to repeated spawning fails of Skeleton_Incandescent_Fighter with reason: TOO_HIGH
[2026/02/09 22:30:42   WARN]    [Spawning|P] Marker 46752152-5ba6-3577-9873-d2fcc4944eb7 at Vector3d{x=1439.2702660034179, y=73.00080738525385, z=300.6868769042969} removed due to repeated spawning fails of Goblin_Scrapper with reason: TOO_HIGH
[2026/02/09 22:30:44   WARN]    [Spawning|P] Marker 3a00c742-6240-305e-b8e3-1d447f9bdc5a at Vector3d{x=1309.4944915771484, y=42.0, z=460.09778785705566} removed due to repeated spawning fails of Skeleton_Incandescent_Mage with reason: TOO_HIGH
[2026/02/09 22:30:44   WARN] [World|default] Task took 98ms 868us 113ns ns: java.util.concurrent.CompletableFuture$AsyncSupply@1a193e94
[2026/02/09 22:30:46   WARN]    [Spawning|P] Marker 40815804-d3a3-3ba7-842a-37718716ee0b at Vector3d{x=1472.8570098876953, y=37.0, z=600.0287704467773} removed due to repeated spawning fails of Skeleton_Incandescent_Fighter with reason: TOO_HIGH
[2026/02/09 22:30:46   WARN]    [Spawning|P] Marker 18c1adda-d7f0-3d80-b38c-6b21d3a8619f at Vector3d{x=1578.8570098876953, y=37.0, z=413.02877044677734} removed due to repeated spawning fails of Skeleton_Incandescent_Fighter with reason: NO_ROOM
[2026/02/09 22:30:46   WARN]    [Spawning|P] Marker b5657a69-d82c-33fa-abe5-d85e500a42bc at Vector3d{x=1262.7860565185547, y=42.0, z=480.8982963562012} removed due to repeated spawning fails of Skeleton_Incandescent_Mage with reason: TOO_HIGH
[2026/02/09 22:30:46   WARN]    [Spawning|P] Marker 6f84c484-19bc-3556-94ee-0ec86ad97cca at Vector3d{x=1236.3136318481445, y=68.0, z=432.17669097595217} removed due to repeated spawning fails of Goblin_Lobber with reason: TOO_HIGH
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 96ms 895us 506ns > TICK_STEP, Has GC Run: true, WorldChunk{x=38, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 131ms 15us 122ns > TICK_STEP, WorldChunk{x=39, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 143ms 352us 510ns > TICK_STEP, WorldChunk{x=40, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 148ms 229us 953ns > TICK_STEP, WorldChunk{x=41, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 148ms 613us 745ns > TICK_STEP, WorldChunk{x=37, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 143ms 168us 543ns > TICK_STEP, WorldChunk{x=35, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 137ms 661us 990ns > TICK_STEP, WorldChunk{x=43, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 143ms 69us 430ns > TICK_STEP, WorldChunk{x=42, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 63ms 195us 102ns > TICK_STEP, WorldChunk{x=46, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 54ms 186us 295ns > TICK_STEP, WorldChunk{x=44, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 39ms 134us 445ns > TICK_STEP, WorldChunk{x=45, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:47   WARN]    [Spawning|P] Marker 5dbc0b8a-d641-3db5-9e06-5ec6fcae1d51 at Vector3d{x=1354.5942376953121, y=36.81916809082031, z=615.0809631103516} removed due to repeated spawning fails of Golem_Firesteel with reason: NO_ROOM
[2026/02/09 22:30:47   WARN]    [Spawning|P] Marker a3b05e41-0261-3947-acf3-5d28ab51bbd1 at Vector3d{x=1530.8570098876953, y=37.0, z=615.0287704467773} removed due to repeated spawning fails of Skeleton_Incandescent_Fighter with reason: TOO_HIGH
[2026/02/09 22:30:47   WARN]    [Spawning|P] Marker 57694c37-c6d1-38e7-8928-d42737bd8375 at Vector3d{x=1627.4944915771484, y=42.0, z=327.09778785705566} removed due to repeated spawning fails of Skeleton_Incandescent_Mage with reason: TOO_HIGH
[2026/02/09 22:30:48   WARN] [World|default] Task took 48ms 198us 95ns ns: java.util.concurrent.CompletableFuture$UniCompose@388b6af8
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 34ms 955us 929ns > TICK_STEP, Has GC Run: true, WorldChunk{x=55, z=10, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 58ms 779us 922ns > TICK_STEP, WorldChunk{x=55, z=9, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 105ms 317us 936ns > TICK_STEP, WorldChunk{x=55, z=16, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 107ms 635us 602ns > TICK_STEP, WorldChunk{x=55, z=18, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 134ms 905us 907ns > TICK_STEP, WorldChunk{x=55, z=15, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 148ms 268us 641ns > TICK_STEP, WorldChunk{x=55, z=17, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 123ms 428us 523ns > TICK_STEP, WorldChunk{x=55, z=19, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 101ms 598us 307ns > TICK_STEP, WorldChunk{x=55, z=22, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 106ms 562us 323ns > TICK_STEP, WorldChunk{x=55, z=21, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 56ms 240us 249ns > TICK_STEP, WorldChunk{x=55, z=23, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 56ms 79us 358ns > TICK_STEP, WorldChunk{x=55, z=20, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:49   WARN]    [Spawning|P] Marker 32f182e9-de20-30b3-8d5d-cf68d88f8f9c at Vector3d{x=1506.1253051757812, y=34.0, z=659.5892915725708} removed due to repeated spawning fails of Skeleton_Incandescent_Fighter with reason: NO_ROOM
[2026/02/09 22:30:49   WARN]    [Spawning|P] Marker d0b36a9d-04d0-381b-9382-c749fa48cc4e at Vector3d{x=1607.3287048339844, y=65.15721130371094, z=314.0991942882538} removed due to repeated spawning fails of Goblin_Miner with reason: NO_ROOM
[2026/02/09 22:30:49   WARN]    [Spawning|P] Marker eba4e34e-249b-33c3-9421-7272ef645941 at Vector3d{x=1581.8570098876953, y=37.0, z=269.02877044677734} removed due to repeated spawning fails of Skeleton_Incandescent_Fighter with reason: NO_ROOM
[2026/02/09 22:30:49   WARN]    [Spawning|P] Marker fd443291-f3b1-311b-8ab4-d23deef1e150 at Vector3d{x=1253.1457061767578, y=41.099143981933594, z=621.361328125} removed due to repeated spawning fails of Skeleton_Incandescent_Mage with reason: TOO_HIGH
[2026/02/09 22:30:49   WARN]    [Spawning|P] Marker 409ec081-32f6-3e18-89ba-254f65685e10 at Vector3d{x=1632.5906567871093, y=71.99942705078125, z=502.3564664306641} removed due to repeated spawning fails of Goblin_Lobber with reason: TOO_HIGH
[2026/02/09 22:30:49   WARN]    [Spawning|P] Marker db12ae2c-465c-3497-8104-fb8221699852 at Vector3d{x=1310.5906567871093, y=65.99942705078125, z=234.3564664306641} removed due to repeated spawning fails of Goblin_Scrapper with reason: TOO_HIGH
[2026/02/09 22:30:49   WARN]    [Spawning|P] Marker 0500a69a-8002-303a-a2c5-dc5489638b37 at Vector3d{x=1352.5942376953121, y=36.81916809082031, z=669.0809631103516} removed due to repeated spawning fails of Golem_Firesteel with reason: NO_ROOM
[2026/02/09 22:30:50   WARN] [World|default] Task took 44ms 293us 939ns ns: java.util.concurrent.CompletableFuture$UniAccept@251f5f68
[2026/02/09 22:30:50 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 46ms 754us 730ns > TICK_STEP, WorldChunk{x=33, z=4, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:51 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 39ms 457us 137ns > TICK_STEP, Has GC Run: true, WorldChunk{x=53, z=25, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.blocktick.BlockTickPlugin$$Lambda/0x00000000778a54b0@69e8b711
[2026/02/09 22:30:54 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 39ms 478us 584ns > TICK_STEP, Has GC Run: true, WorldChunk{x=52, z=0, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.builtin.fluid.FluidPlugin$$Lambda/0x0000000077a30928@2561d61
[2026/02/09 22:30:54 SEVERE] [World|default] Took too long to run pre-load process hook for chunk: 44ms 210us 583ns > TICK_STEP, WorldChunk{x=51, z=0, flags=00000000000000000000000000000100}, Hook: com.hypixel.hytale.server.core.modules.block.BlockModule$$Lambda/0x0000000077976308@2b5ca574
[2026/02/09 22:30:57   INFO]        [Hytale] b0c9bca4-3c95-4b84-9ebe-05605fd90802 - HubTou at QuicConnectionAddress{connId=6cae3b89a0a02fbc32751a3e46fa9dca249594f7} (/MY_IP_ADDRESS:2168, streamId=0) left with reason: Disconnect - Player leave
[2026/02/09 22:30:57   INFO]        [Hytale] {Playing(null (null, streamId=0)), b0c9bca4-3c95-4b84-9ebe-05605fd90802, HubTou} was closed.
[2026/02/09 22:30:57   INFO]    [Universe|P] Removing player 'HubTou' (b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:30:57   INFO] [QUICTransport] Connection closed: QuicheQuicConnectionStats[recv=4634, sent=37391, lost=0, retrans=1, sentBytes=27796337, recvBytes=306858, lostBytes=0, streamRetransBytes=21, pathsCount=1]
[2026/02/09 22:30:57   INFO]  [Objectives|P] Checking objectives for disconnecting player 'HubTou' (b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:30:57   INFO]  [Objectives|P] Processing 0 active objectives for 'HubTou' (b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:30:57   INFO] [PlayerSystems] Removing player 'HubTou (HubTou)' from world 'default' (b0c9bca4-3c95-4b84-9ebe-05605fd90802)
[2026/02/09 22:31:01   WARN] [UpdateLocationSystems] Entity has moved into a chunk that isn't currently loaded! 39, 10, com.hypixel.hytale.server.core.modules.entity.component.TransformComponent@39554cea
```

It works, it's possible to connect/disconnect from the server. Thanks PaddyMac!

Now time to test the server a little bit and explore the [mods available](https://www.curseforge.com/hytale)...

---
[Comments for this post](https://github.com/HubTou/HubTou/discussions/7)
