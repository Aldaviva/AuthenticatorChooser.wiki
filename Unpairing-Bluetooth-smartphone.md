If you have already paired a phone with Windows to provide FIDO passkeys over Bluetooth, it will appear in the credentials dialog box.

<img src="https://github.com/Aldaviva/AuthenticatorChooser/assets/1417794/cca0d587-ad1e-4eb9-8594-00afca4ca2f5" width="456" alt="Windows Security prompt with paired phone" />

When an exisiting phone is an option, AuthenticatorChooser will pre-select the Security key option, but will not submit it, in case you want to use the phone option.

To [remove the phone option](https://answers.microsoft.com/en-us/windows/forum/all/how-do-i-remove-an-old-device-from-windows/e4e5fcd5-f281-46b0-b0be-aaa4451a6335?page=1#:~:text=I%20just%20had%20this%20question%20and%20I%27ve%20found%20that%20this%20is%20stored%20in%20the%20registry%2C%20as%20keys%20under%20%0AHKEY_USERS%5CS%2D1%2D5%2D20%5CSoftware%5CMicrosoft%5CCryptography%5CFIDO%5C(Account%20SID)%5CLinkedDevices), you can delete the subkey in `HKEY_USERS\S-1-5-20\Software\Microsoft\Cryptography\FIDO\<Your user SID>\LinkedDevices` which has its `Name` value set to the phone's name that you want to remove.

You may also back up or rename the subkey if you want to restore it later. Changes take effect the next time the credential prompt appears, without needing to sign out or reboot first.

<img src="https://github.com/Aldaviva/AuthenticatorChooser/assets/1417794/7d0b0c58-7e4e-4e41-89cc-539166ccf78d" width="456" alt="Windows Security prompt without paired phone" />
