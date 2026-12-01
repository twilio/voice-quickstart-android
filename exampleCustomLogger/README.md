# Twilio Voice Custom Logger Example

The project demonstrates how to use Twilio's Programmable Voice SDK with a custom logger that writes the SDK's log messages to a file and, optionally, streams them to a websocket server.

**exampleCustomLogger** installs a `LoggerInterface` implementation with `Voice.setLogger(...)`. Every message the SDK emits is formatted by `CustomLogger` and written to Logcat and to a log file, and streamed to a websocket if one is configured.

- `CustomLoggerApplication` sets the SDK log levels and installs the logger in `onCreate()`, before anything else uses the SDK.
- `CustomLogger` implements `LoggerInterface`. It writes each message to Logcat and passes the formatted line to every `LogWriter` it has.
- `LogWriter` is the interface for a log destination. `FileLogWriter` and `WebSocketLogWriter` implement it.
- `FileLogWriter` appends lines to the file on a background thread, so logging never blocks the caller. When the file reaches 5 MB it is renamed to `twilio-voice.log.1` (replacing any previous one) and a new file is started, so the logs use at most about 10 MB.
- `WebSocketLogWriter` streams each line as a text message over a websocket (OkHttp). It is only installed when `logServerUrl` is set. Lines logged before the connection opens are buffered (up to 1000) and sent once it does, and it reconnects automatically if the connection drops.
- `CustomLoggerActivity` makes a call and shows the end of the log file, so you can see the messages arrive.

Each line in the file is `timestamp LEVEL tag message`, with the stack trace appended when there is one.

### Setup

Refer to the [README](https://github.com/twilio/voice-quickstart-android/blob/master/README.md) for instructions on how to generate an access token and make an outbound `Call`.
In [step 6](https://github.com/twilio/voice-quickstart-android#6-run-the-app), update the placeholder of `accessToken` with the access token string you copied in `CustomLoggerActivity.java`.

### Receiving incoming calls

Incoming calls arrive as FCM push notifications, so the module needs its own `google-services.json`. Follow the quickstart README for the Firebase and Twilio side:

1. [Generate `google-services.json`](https://github.com/twilio/voice-quickstart-android#1-generate-google-servicesjson) for the package name `com.twilio.examplecustomlogger`, and put it in the `exampleCustomLogger` directory (not `app`).
2. [Create a Push Credential](https://github.com/twilio/voice-quickstart-android#7-create-a-push-credential-using-your-fcm-service-account-key) from your FCM service account key, and add its SID to the access token's Voice grant.
3. [Trigger an incoming call](https://github.com/twilio/voice-quickstart-android#8-receiving-an-incoming-notification) with your server's `/place-call` endpoint.

`google-services.json` is gitignored, so it is never committed. If the file is missing the module still builds and can make outbound calls, but it cannot register for push or receive calls.

When a call comes in, `IncomingCallService` shows a notification with Accept and Reject actions, handled by `CallActionReceiver`.

### Running

Build and run the **exampleCustomLogger** module, make a call, and press **Refresh log** to see the SDK's log messages.

The log file is `twilio-voice.log` in the app's external files directory. The path is shown in the app. To copy it to your computer:

    adb pull /sdcard/Android/data/com.twilio.examplecustomlogger/files/logs/twilio-voice.log

If external storage is unavailable the file is written to the app's internal `files/logs` directory instead.

### Streaming logs to a websocket

The log file is always written. To also stream the logs live, run the websocket server in [`websocketServer`](websocketServer), which exposes itself with ngrok and build the app with the `wss://` URL it prints. If `logServerUrl` is empty, the app does not create the websocket writer and nothing is streamed.

#### 1. Start the server

You need [Node.js](https://nodejs.org) 18 or later and a free [ngrok](https://ngrok.com) account. Copy your authtoken from the [ngrok dashboard](https://dashboard.ngrok.com/get-started/your-authtoken), then run:

    cd exampleCustomLogger/websocketServer
    npm install
    NGROK_AUTHTOKEN=<your authtoken> npm start

The server prints each log line it receives as-is, along with status messages such as when a client connects. It opens the tunnel and prints the URL to use:

    Tunnel open. Add this to local.properties:
      logServerUrl=wss://abc123.ngrok.app

Without `NGROK_AUTHTOKEN` the server only listens locally on port 8080 (set `PORT` to change it), but the app can't connect to it. Android blocks cleartext `ws://` traffic by default, so the app needs the `wss://` tunnel URL.

#### 2. Build the app with the URL

Set `logServerUrl` to the URL the server printed, either in `local.properties`:

    logServerUrl=wss://abc123.ngrok.app

or on the command line, which overrides `local.properties`:

    ./gradlew :exampleCustomLogger:installDebug -PlogServerUrl=wss://abc123.ngrok.app

The URL is compiled into the app, so rebuild and reinstall after changing it. The URL changes every time the server restarts, unless you use a reserved ngrok domain. Run the app and make a call. Each SDK log line appears in the terminal running the server, in the same format as the file.

#### Notes

- With `SIGNALING` at `ALL`, the streamed logs contain each SIP message in full, including the `X-Twilio-AccessToken` header of the INVITE, so the stream carries a live access token as well as call details. Anyone who can reach the tunnel URL or read the server's output can see it.
- Keep the tunnel running only while you are debugging, and use a short-lived access token.

### Choosing what is logged

The logger only receives the messages that pass the SDK's log level. `CustomLoggerApplication` sets it like this:

    Voice.setLogLevel(LogLevel.DEBUG);
    Voice.setModuleLogLevel(LogModule.SIGNALING, LogLevel.ALL);
    Voice.setModuleLogLevel(LogModule.WEBRTC, LogLevel.ALL);

Lower these levels to log less. With `SIGNALING` at `ALL`, the SDK logs each SIP message in full, including the `X-Twilio-AccessToken` header of the INVITE, so the log file holds a live access token as well as call details. The file is not encrypted, and on Android 9 (the minSdk) other apps with storage permission can read the app's external files directory where it is stored. Do not ship an app that writes verbose logs without deciding who may read them.
