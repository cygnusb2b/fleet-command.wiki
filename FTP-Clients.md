This page includes setup instructions for configuring a FTP client to connect using SFTP to your development environment.

## Generic Instructions
- Ensure your FTP client is capable of using SFTP, or FTP over an SSH connection.
- Set up an SFTP connection using the hostname, username, and password from the [Home](https://github.com/cygnusb2b/fleet-command/wiki) page.

## Cyberduck Configuration
The recommended FTP client for Windows and Mac OSX is [Cyberduck](https://cyberduck.io/). (Note for OSX Users -- The `.zip` file is free, the App store installer is paid.) After installation, follow the steps below to configure your FTP client.
- After opening Cyberduck, select `Open Connection`.
- Specify SFTP as the connection type
- Specify Hostname, username, and password, then click Connect.
![Cyberduck Connection Settings](https://s3.amazonaws.com/cygnusimages/fleet-commander/connection_settings.png1)
- Click allow for the server key verification.
![Cyberduck Fingerprint](https://s3.amazonaws.com/cygnusimages/fleet-commander/fingerprint.png)
