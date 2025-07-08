When run without any arguments, this program listens for Windows Security dialog boxes and automatically chooses the Security Key option when it appears, as long as the only other option is pairing a new phone.

To use these arguments, append them to the program filename when starting AuthenticatorChooser, such as in a command prompt, shortcut file, or the autostart registry key <code>HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run</code> based on how you run it. For example, depending on your installation directory, you could run
```bat
"C:\Program Files\AuthenticatorChooser\AuthenticatorChooser.exe" --skip-all-non-security-key-options
```

<dl>
<dt><code>--autostart-on-logon</code></dt>
<dd>Registers AuthenticatorChooser as a startup program in your Windows user account. This will make Windows start this program whenever you log in. When running this program with this argument, it will also leave it running normally in the background, so you don't need to run it a second time without this argument. You only need to run with this argument once, because after that it will still be registered as a startup program from the first time this argument was used.</dd>

<dt><code>--help</code></dt>
<dd>Show usage information in a dialog box.</dd>

<dt><code>--log[=filename]</code></dt>
<dd>Enable debug message logging to a text file on disk. If you pass a <code>filename</code>, you can specify the path of the file (absolute or relative to the process working directory) where logs should be written, such as <code>--log="AuthenticatorChooser.log"</code> or <code>--log="%USERPROFILE%\Desktop\AuthenticatorChooser.log"</code>. If you don't pass a filename, as in <code>--log</code>, then the log file will be saved to <code>%TEMP%\AuthenticatorChooser.log</code>. If you don't pass this argument at all, the log file will not be created or written to.</dd>

<dt><code>--skip-all-non-security-key-options</code></dt>
<dd>By default, this program skips the "iPhone, iPad, or Android device" option and chooses "Security key" only if it is the sole other choice. This means it will not skip other options like existing paired phones, fingerprints, PINs, or facial recognition. This argument lets you skip these additional options as well, if you're someone who absolutely, positively always wants to use a USB security key without exception. Remember that holding <kbd>Shift</kbd> while a Windows Security dialog box appears will temporarily disable AuthenticatorChooser from interacting with it, in case you need to pick another option manually.</dd>
</dl>