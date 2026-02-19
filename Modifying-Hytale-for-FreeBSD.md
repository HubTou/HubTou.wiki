# Modifying Hytale for FreeBSD
In the [previous post](https://github.com/HubTou/HubTou/wiki/Trying-to-make-an-Hytale-server-on-FreeBSD), I showed how to run an [Hytale](https://hytale.com/) server on FreeBSD.

However the platform was unrecognized, which led to the impossibility to save credentials and thus required interactive rather than automated restart, which is a real pain for a headless server!

So let's see how we can correct this!

## The problem
Right after starting a server, here's what we see on the console:
```
[2026/02/15 14:21:35   WARN]           [HardwareUtil] Failed to get Hardware UUID
java.lang.RuntimeException: Unknown OS!
        at com.hypixel.hytale.common.util.HardwareUtil.getUUID(HardwareUtil.java:165)
        at com.hypixel.hytale.server.core.HytaleServer.lambda$new$1(HytaleServer.java:264)
        at io.sentry.Scopes.configureScope(Scopes.java:731)
        at io.sentry.Sentry.configureScope(Sentry.java:1114)
        at io.sentry.Sentry.configureScope(Sentry.java:1104)
        at com.hypixel.hytale.server.core.HytaleServer.<init>(HytaleServer.java:263)
        at com.hypixel.hytale.LateMain.lateMain(LateMain.java:54)
        at com.hypixel.hytale.Main.main(Main.java:43)
```

And after authenticating (with "*/auth login device*"), if we try to activate credentials persistence (with "*/auth persistence Encrypted*"), we get:
```
Authentication successful! Use '/auth status' to view details.
WARNING: Credentials stored in memory only - they will be lost on restart!
To persist credentials, run: /auth persistence <type>
Available types: Memory, Encrypted
[2026/02/15 14:22:40   INFO]                 [CommandManager] Console executed command: auth persistence Encrypted
[2026/02/15 14:22:40   WARN]                   [HardwareUtil] Failed to get Hardware UUID
java.lang.RuntimeException: Unknown OS!
    at com.hypixel.hytale.common.util.HardwareUtil.getUUID(HardwareUtil.java:165)
    at com.hypixel.hytale.server.core.auth.EncryptedAuthCredentialStore.deriveKey(EncryptedAuthCredentialStore.java:83)
    at com.hypixel.hytale.server.core.auth.EncryptedAuthCredentialStore.<init>(EncryptedAuthCredentialStore.java:72)
    at com.hypixel.hytale.server.core.auth.EncryptedAuthCredentialStoreProvider.createStore(EncryptedAuthCredentialStoreProvider.java:34)
    at com.hypixel.hytale.server.core.auth.ServerAuthManager.swapCredentialStoreProvider(ServerAuthManager.java:548)
    at com.hypixel.hytale.server.core.command.commands.server.auth.AuthPersistenceCommand$SetPersistenceVariant.executeSync(AuthPersistenceCommand.java:89)
    at com.hypixel.hytale.server.core.command.system.basecommands.CommandBase.execute(CommandBase.java:48)
    at com.hypixel.hytale.server.core.command.system.AbstractCommand.acceptCall0(AbstractCommand.java:758)
    at com.hypixel.hytale.server.core.command.system.AbstractCommand.checkForExecutingSubcommands(AbstractCommand.java:817)
    at com.hypixel.hytale.server.core.command.system.AbstractCommand.acceptCall0(AbstractCommand.java:677)
    at com.hypixel.hytale.server.core.command.system.AbstractCommand.checkForExecutingSubcommands(AbstractCommand.java:803)
    at com.hypixel.hytale.server.core.command.system.AbstractCommand.acceptCall0(AbstractCommand.java:677)
    at com.hypixel.hytale.server.core.command.system.AbstractCommand.acceptCall(AbstractCommand.java:656)
    at com.hypixel.hytale.server.core.command.system.CommandManager.runCommand(CommandManager.java:279)
    at com.hypixel.hytale.server.core.command.system.CommandManager.lambda$handleCommand$0(CommandManager.java:254)
    at java.base/java.util.concurrent.ForkJoinTask$RunnableExecuteAction.compute(ForkJoinTask.java:1750)
    at java.base/java.util.concurrent.ForkJoinTask$RunnableExecuteAction.compute(ForkJoinTask.java:1742)
    at java.base/java.util.concurrent.ForkJoinTask$InterruptibleTask.exec(ForkJoinTask.java:1659)
    at java.base/java.util.concurrent.ForkJoinTask.doExec(ForkJoinTask.java:511)
    at java.base/java.util.concurrent.ForkJoinPool$WorkQueue.topLevelExec(ForkJoinPool.java:1450)
    at java.base/java.util.concurrent.ForkJoinPool.runWorker(ForkJoinPool.java:2019)
    at java.base/java.util.concurrent.ForkJoinWorkerThread.run(ForkJoinWorkerThread.java:187)

[2026/02/15 14:22:40   WARN]   [EncryptedAuthCredentialStore] Cannot derive encryption key - encrypted storage will not persist credentials
[2026/02/15 14:22:40   WARN]   [EncryptedAuthCredentialStore] Cannot save credentials - no encryption key available
[2026/02/15 14:22:40   WARN]   [EncryptedAuthCredentialStore] Cannot save credentials - no encryption key available
[2026/02/15 14:22:40   INFO]              [ServerAuthManager] Swapped credential store to: EncryptedAuthCredentialStoreProvider
Credential storage changed to: Encrypted
```

So we need to do something about this *HardwareUtil.java* file in *com.hypixel.hytale.common.util.HardwareUtil.getUUID()*...

## Obtaining the Hytale server source code
Assuming you made an unprivileged user account named *hytale*, do the following commands on our modified Hytale server (the one where we injected the FreeBSD Netty library):
```bash
mkdir WORK
cd WORK
tar xzf ~hytale/Server/HytaleServer.jar
cd ..
```

We now have a directory tree full of class files (the Java equivalent of the object files in C).

To obtain the source code from that, we'll need a Java decompiler.

Back when I was writing Minecraft mods, plugins and tools, I had good results with [CFR](https://www.benf.org/other/cfr/), which latest versions can be found [here](https://github.com/leibnitz27/cfr/releases).

So let's use it on the interesting files:
```bash
fetch https://github.com/leibnitz27/cfr/releases/download/0.152/cfr-0.152.jar
cd WORK
java -jar ../cfr-0.152.jar com/hypixel/hytale/common/util/*.class --outputdir .
cd ..
```

## Examining the interesting files
Here's the relevant part of *WORK/com/hypixel/hytale/common/util/HardwareUtil.java* (Hytale's source code is not obfuscated to ease modding):
```java
    @Nullable
    public static UUID getUUID() {
        try {
            return switch (SystemUtil.TYPE) {
                default -> throw new MatchException(null, null);
                case SystemUtil.SystemType.WINDOWS -> WINDOWS.get();
                case SystemUtil.SystemType.LINUX -> LINUX.get();
                case SystemUtil.SystemType.MACOS -> MAC.get();
                case SystemUtil.SystemType.OTHER -> throw new RuntimeException("Unknown OS!");
            };
        }
        catch (Exception e) {
            ((HytaleLogger.Api)LOGGER.at(Level.WARNING).withCause(e)).log("Failed to get Hardware UUID");
            return null;
        }
    }
```

So OK, there's nothing for FreeBSD and it seems quite simple.

And here's the relevant part of *WORK/com/hypixel/hytale/common/util/SystemUtil.java* which is referenced in the previous code excerpt:
```java
public class SystemUtil {
    public static final SystemType TYPE = SystemUtil.getSystemType();

    @Nonnull
    private static SystemType getSystemType() {
        String osName = System.getProperty("os.name");
        if (osName.startsWith("Windows")) {
            return SystemType.WINDOWS;
        }
        if (osName.startsWith("Mac OS X")) {
            return SystemType.MACOS;
        }
        if (osName.startsWith("Linux")) {
            return SystemType.LINUX;
        }
        if (osName.startsWith("LINUX")) {
            return SystemType.LINUX;
        }
        return SystemType.OTHER;
    }

    public static boolean getEnvBoolean(@Nonnull String name) {
        String value = System.getenv(name);
        if (value == null) {
            return false;
        }
        return !"false".equalsIgnoreCase(value) && !"0".equals(value) && !"no".equalsIgnoreCase(value);
    }

    public static enum SystemType {
        WINDOWS,
        MACOS,
        LINUX,
        OTHER;

    }
}
```

## Creating the required patches
First I need to now what *System.getProperty("os.name")* will return for FreeBSD.

Let's write a simple Hello world program named *Main.java* for that:
```java
public class Main {
    public static void main(String[] args) {
        String os = (String) System.getProperty("os.name");
        System.out.println(os);
    }
}
```

Now compile and run it:
```bash
$ javac Main.java
$ java Main
FreeBSD
```

OK, easy! Now write the patches...

```
$ cd WORK
$ cp com/hypixel/hytale/common/util/SystemUtil.java com/hypixel/hytale/common/util/SystemUtil.java.ORIG
$ vi com/hypixel/hytale/common/util/SystemUtil.java
$ diff -ruN com/hypixel/hytale/common/util/SystemUtil.java.ORIG com/hypixel/hytale/common/util/SystemUtil.java > ../SystemUtil.diff
$ cat ../SystemUtil.diff
--- com/hypixel/hytale/common/util/SystemUtil.java.ORIG 2026-02-18 22:10:39.371403000 +0100
+++ com/hypixel/hytale/common/util/SystemUtil.java      2026-02-18 22:12:38.526160000 +0100
@@ -3,12 +3,9 @@
  */
 package com.hypixel.hytale.common.util;

-import javax.annotation.Nonnull;
-
 public class SystemUtil {
     public static final SystemType TYPE = SystemUtil.getSystemType();

-    @Nonnull
     private static SystemType getSystemType() {
         String osName = System.getProperty("os.name");
         if (osName.startsWith("Windows")) {
@@ -23,10 +20,13 @@
         if (osName.startsWith("LINUX")) {
             return SystemType.LINUX;
         }
+        if (osName.startsWith("FreeBSD")) {
+            return SystemType.FREEBSD;
+        }
         return SystemType.OTHER;
     }

-    public static boolean getEnvBoolean(@Nonnull String name) {
+    public static boolean getEnvBoolean(String name) {
         String value = System.getenv(name);
         if (value == null) {
             return false;
@@ -38,6 +38,7 @@
         WINDOWS,
         MACOS,
         LINUX,
+        FREEBSD,
         OTHER;

     }
```

I removed the *@Nonnull* annotations because I had difficulties recompiling with them. Otherwise nothing difficult here...

And here's the *HardwareUtil.java* patch:
```
$ cp com/hypixel/hytale/common/util/HardwareUtil.java com/hypixel/hytale/common/util/HardwareUtil.java.ORIG
$ vi com/hypixel/hytale/common/util/HardwareUtil.java
$ diff -ruN com/hypixel/hytale/common/util/HardwareUtil.java.ORIG com/hypixel/hytale/common/util/HardwareUtil.java > ../HardwareUtil.diff
$ cat ../HardwareUtil.diff
--- com/hypixel/hytale/common/util/HardwareUtil.java.ORIG       2026-02-18 22:28:59.849048000 +0100
+++ com/hypixel/hytale/common/util/HardwareUtil.java    2026-02-18 23:11:02.772563000 +0100
@@ -15,7 +15,6 @@
 import java.util.logging.Level;
 import java.util.regex.Matcher;
 import java.util.regex.Pattern;
-import javax.annotation.Nullable;

 public class HardwareUtil {
     private static final HytaleLogger LOGGER = HytaleLogger.forEnclosingClass();
@@ -40,6 +39,22 @@
         }
         throw new RuntimeException("Failed to get hardware UUID for Windows - registry, PowerShell, and wmic all failed");
     });
+    private static final Supplier<UUID> FREEBSD = SupplierUtil.cache(() -> {
+        UUID uuid;
+        UUID machineId = HardwareUtil.readMachineIdFile(Path.of("/etc/machine-id", new String[0]));
+        if (machineId != null) {
+            return machineId;
+        }
+        String output = HardwareUtil.runCommand("/sbin/sysctl", "-n", "kern.hostuuid");
+        if (output != null && (uuid = UUID.fromString(output)) != null) {
+            return uuid;
+        }
+        machineId = HardwareUtil.readMachineIdFile(Path.of("/var/lib/dbus/machine-id", new String[0]));
+        if (machineId != null) {
+            return machineId;
+        }
+        throw new RuntimeException("Failed to get hardware UUID for FreeBSD - all methods failed");
+    });
     private static final Supplier<UUID> MAC = SupplierUtil.cache(() -> {
         Matcher matcher;
         String output = HardwareUtil.runCommand("/usr/sbin/ioreg", "-rd1", "-c", "IOPlatformExpertDevice");
@@ -84,7 +99,6 @@
         throw new RuntimeException("Failed to get hardware UUID for Linux - all methods failed");
     });

-    @Nullable
     private static String runCommand(String ... command) {
         try {
             Process process = new ProcessBuilder(command).start();
@@ -99,7 +113,6 @@
         return null;
     }

-    @Nullable
     private static UUID parseUuidFromOutput(String output) {
         Matcher matcher = UUID_PATTERN.matcher(output);
         if (matcher.find()) {
@@ -108,7 +121,6 @@
         return null;
     }

-    @Nullable
     private static UUID readMachineIdFile(Path path) {
         try {
             if (!Files.isReadable(path)) {
@@ -125,12 +137,12 @@
         }
     }

-    @Nullable
     public static UUID getUUID() {
         try {
             return switch (SystemUtil.TYPE) {
                 default -> throw new MatchException(null, null);
                 case SystemUtil.SystemType.WINDOWS -> WINDOWS.get();
+                case SystemUtil.SystemType.FREEBSD -> FREEBSD.get();
                 case SystemUtil.SystemType.LINUX -> LINUX.get();
                 case SystemUtil.SystemType.MACOS -> MAC.get();
                 case SystemUtil.SystemType.OTHER -> throw new RuntimeException("Unknown OS!");
```

On FreeBSD, like in Linux, the machine UUID can be retrieved in the */etc/machine-id* file or in */var/lib/dbus/machine-id* if the [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/) middleware is installed.
It can also be obtained through the *kern.hostuuid* sysctl variable:
```bash
$ cat /etc/machine-id
000000000000000000000cc47ad89c30
$ sysctl -n kern.hostuuid
00000000-0000-0000-0000-0cc47ad89c30
```

If need be, these patches can be reapplied on the original source code with the following commands:
```bash
$ patch < ../SystemUtil.diff
$ patch < ../HardwareUtil.diff
```

## Recompiling the modified sources
No issues there:
```bash
$ javac com/hypixel/hytale/common/util/SystemUtil.java
$ javac com/hypixel/hytale/common/util/HardwareUtil.java
```

## Rebuilding the Hytale server jar
First I need to clean the things I don't want in the server jar, and then rebuild the jar file from its manifest:
```bash
$ find . -name "*.java" -exec rm {} \;
$ find . -name "*.ORIG" -exec rm {} \;
$ jar cmf META-INF/MANIFEST.MF ../HytaleServer.jar .
```

## Trying the patched Hytale server
We just need to copy this patched *HytaleServer.jar* file into the *~hytale/Server* directory and run it.

Long story short, it just works and it's now possible to use the "*/auth persistence Encrypted*" command to save credentials :-)

I'll now modify my [Hytale4FreeBSD](https://github.com/HubTou/Hytale4FreeBSD) launch script to include all these steps automatically.

Have a nice day!

---
[Comments for this post](https://github.com/HubTou/HubTou/discussions/8)