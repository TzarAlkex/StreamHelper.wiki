### So you installed StreamHelper. Now what?

StreamHelper is a desktop application whose main purpose is to provide notifications when the streamers you follow on Twitch, or Mixer goes live. Further it makes it easy to launch your browser to the channel, or opening the stream in your video player of choice (for example MPC-HC or VLC) if you have [Streamlink](https://github.com/streamlink/streamlink) installed.

So why use StreamHelper over already established solutions?
For one thing, it's efficient. It has a much smaller footprint than using a web browser or something like the Twitch app for notifications and viewing streams.  
The integration with Streamlink also makes for a great watching experience if you're into that (normally it's started from cmd).

StreamHelper runs in your system tray. It is how you interact and use the application.  
![Screenshot #1](./images/userguide/1.png?raw=true "Screenshot #1")

Without configuration it does nothing, so the first step is to click the icon in the system tray:  
![Screenshot #2](./images/userguide/2.png?raw=true "Screenshot #2")

Go click on Settings to start setting things up.  
![Screenshot #3](./images/userguide/3.png?raw=true "Screenshot #3")

A quick explanation of the first tab:
1. How often the application updates, downloads new data from the sites.
2. How long after a "now streaming" notification to ignore more such notifications from that same user.
3. Speaks for itself.
4. Used for debugging. Can generate a lot of data so it's usage is discouraged.

### I suggest leaving these at the default settings.

Let me take you through configuring and in the end watching a stream. I will use Twitch in this example but the instructions are the same for Mixer. Any important differences will be mentioned.  
![Screenshot #4](./images/userguide/4.png?raw=true "Screenshot #4")

Fill in your username. Note that on Twitch you may have a displayname, you can't put that in. If you are confused, just use your name as it is in the url for your page. Example=  
![Screenshot #5](./images/userguide/5.png?raw=true "Screenshot #5")

Click "Get ID". If the bottom fields are updated that means it worked. If not, make sure you put your name correctly and try again.  
![Screenshot #6](./images/userguide/6.png?raw=true "Screenshot #6")

You can close the settings now.

Either wait, or click "Refresh" in the tray menu to immediately start getting data. Progress is shown by the tray icon changing to a "T" (for Twitch), a "M" (for Mixer) and finally turning back to normal.

("blob" notification when first starting)  
![Screenshot #7](./images/userguide/7.png?raw=true "Screenshot #7")

("normal" notification)  
![Screenshot #8](./images/userguide/8.png?raw=true "Screenshot #8")

Clicking the notification itself does not do anything.

### Use the tray menu to watch streams.  
![Screenshot #9](./images/userguide/9.png?raw=true "Screenshot #9")

* Left click to open stream in browser (or Streamlink if installed (Mixer is currently not supported by Streamlink and will always open in browser)).
* Ctrl+click to mark as favorite [F] (extra alarm on notifications). Ctrl-click again to ignore [i] (no notifications). Ctrl-click again to reset.
* Vodcasts on Twitch have no notifications and are marked with [v].
* If you have Streamlink you can shift-click to get a dialog where you can watch in other qualities and even start downloads. Use the "Play from clipboard" button if you have copied a link and want to watch/download it.  
![Screenshot #10](./images/userguide/10.png?raw=true "Screenshot #10")

### Customizations for appx include:
* Dealing with the different way autostart works (using <https://github.com/sylveon/CentennialStartupHelper>).
* Moving configuration and logs out of the application directory.
* Don't check for and notify when a new version of StreamHelper is available for download (let the Microsoft Store deal with this 😉).

### Some things I hope to add in the future:
* Real actionable notifications instead of the balloon tips that Win10 just happens to display nicely (imagine clicking a notification and the video opens)!
* Chatting. I imagine either as a built in web component or by supporting a chat application such as [Tc](http://gettc.xyz/). Possibly both seeing as Tc only support Twitch.
* A replacement for the tray menu list. I would like to be able to show thumbnails, how long the streams have been going, status text etc in a nice way.

### Have fun! 🐱‍💻

![Screenshot #11](./images/userguide/11.png?raw=true "Screenshot #11")



