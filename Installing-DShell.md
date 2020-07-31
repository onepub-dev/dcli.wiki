# Overview
DShell includes an installer which installs Dart and DShell.

## Path management.
The installer will update the OS specific paths however as always you will need to restart your shell before the PATH is updated.

If you need to run dshell or dart related commands as part of your installer then you need to update the path for your install script.

How you do this varies by OS. After each of the below install instructions are OS specific details of updating your path which are ONLY required if you need the new path during the actual install.

If you are using a dshell script to do the install (yes this is possible if you compile the script) then you can use:
```
Env().pathAppend('/usr/lib/dart/bin');
Env().pathAppend('${HOME}/.pub-cache/bin');
Env().pathAppend('${HOME}/.dshell/bin');
```

## Linux

```bash
sudo apt-get install --no-install-recommends -y wget ca-certificates gnupg2
wget https://raw.githubusercontent.com/bsutton/dshell/master/bin/linux/dshell_install -O dshell_install
chmod +x dshell_install
./dshell_install

```
OS path changes if required during installation:

export PATH="${PATH}":/usr/lib/dart/bin:"${HOME}/.pub-cache/bin":"${HOME}/.dshell/bin"


# Windows
DShell uses symlinks to create virtual projects. To use symlinks without elevated privileges you need to enable windows [developer mode](https://docs.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development?redirectedfrom=MSDN)

```cmd
curl https://raw.githubusercontent.com/bsutton/dshell/master/bin/windows/dshell_install.exe -o dshell_install.exe
./dshell_install.exe
```

# Install manually
To install Dart and DShell manually:

Install Dart as per:

https://dart.dev/get-dart

Once Dart is installed you can install DShell.

```bash
pub global activate dshell
dshell install
```

Now lets create and run our first DShell script.

To create a script we can use the dshell create command.

e.g.
```bash
dshell create test.dart
```
As part of the creation process we need to fetch the set of dependencies for your script. DShell starts a background process to fetch your dependencies.

```bash
cli> mkdir dtest
cli> cd dtest
cli> dshell create test.dart
Creating project.
DShell clean started in the background.

To run your script:
  ./test.dart
cli>
```

The `dshell create test.dart` command creates a basic hello world script.

If you cat/type the contents you should see:

```dart
#! /usr/bin/env dshell
import 'package:dshell/dshell.dart';

void main() {
  print("Hello World");
}
```

You can now run you script:

```bash
cli>./test.dart
Hello World
```

If you run you script immediately after creating it, the background 'clean' may still be running.

In which case you may see the message:

```bash
./test.dart
Waiting for clean to complete...
Hello World
```
The clean process is a once off process and only needs to be run again if you change your dependencies.

Note for Flutter users:

I had a problem with my installation where the flutter internal version of the dart-sdk was on my path before the os version. I don't believe the flutter dart-sdk should be on your path. Removing it from my path allowed me to developed cli apps as well as flutter.