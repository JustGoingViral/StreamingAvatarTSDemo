# Repository Snapshot - StreamingAvatarTSDemo

This document contains a complete snapshot of all source code and configuration files in the StreamingAvatarTSDemo repository.

---

## Table of Contents

1. [Root Directory Files](#root-directory-files)
   - .gitignore
   - README.md
   - package.json
   - config-overrides.js
   - tsconfig.json
2. [Public Directory](#public-directory)
   - public/index.html
   - public/manifest.json
3. [Source Directory](#source-directory)
   - src/index.tsx
   - src/index.css
   - src/App.tsx
   - src/App.css
   - src/react-app-env.d.ts
4. [Client Directory](#client-directory)
   - Client/package.json
   - Client/tsconfig.json
   - Client/public/index.html
   - Client/public/manifest.json
   - Client/src/index.tsx
   - Client/src/index.css
   - Client/src/App.tsx
   - Client/src/App.css
   - Client/src/react-app-env.d.ts
   - Client/src/components/canvas-render.tsx
   - Client/src/components/styles.module.css
5. [Server Directory](#server-directory)
   - Server/package.json
   - Server/server.js
   - Server/.env

---

## Root Directory Files

### .gitignore

```
node_modules
.idea

```

---

### README.md

```markdown
# This repo will be deprecated

Due to the deprecation of **Create-React-App**, which this repo uses, we will be updating a new starter project going forward.

Please use our **NextJS Starter Project**. You can install it here: [https://github.com/HeyGen-Official/StreamingAvatarNextJSDemo]

Both this repo and the NextJS repo make use of our Streaming Avatar SDK. Leave feedback for the SDK [here](https://github.com/HeyGen-Official/StreamingAvatarSDK/discussions).

### Setting up the Create-React-App demo

1. Clone this repo

2. Navigate to the containing folder in your terminal

3. Run `npm install` (assuming you have npm installed. If not, please follow these instructions: https://docs.npmjs.com/downloading-and-installing-node-js-and-npm/)

4. Go to the 'Server' folder, and enter your HeyGen Enterprise API Token or Trial Token in the `.env` file. Replace `PLACEHOLDER-API-KEY` with your API key. This will allow the Client app to generate secure Access Tokens with which to create streaming sessions.

    You can retrieve either the API Key or Trial Token by logging in to HeyGen and navigating to this page in your settings: [https://app.heygen.com/settings?nav=API]. NOTE: use the trial token if you don't have an enterprise API token yet.

5. Run `npm start`

### Difference between Trial Token and Enterprise API Token

The HeyGen Trial Token is available to all users, not just Enterprise users, and allows for testing of the Streaming API, as well as other HeyGen API endpoints.

Each Trial Token is limited to 3 concurrent streaming sessions. However, every streaming session you create with the Trial Token is free of charge, no matter how many tasks are sent to the avatar. Please note that streaming sessions will automatically close after 10 minutes of no tasks sent.

If you do not 'close' the streaming sessions and try to open more than 3, you will encounter errors including stuttering and freezing of the Streaming Avatar. Please endeavor to only have 3 sessions open at any time while you are testing the Streaming Avatar API with your Trial Token.

### Starting sessions

NOTE: Make sure you have enter your token into the `.env` file and run `npm start`.

To start your 'session' with a Streaming Avatar, first click the 'start' button. If your HeyGen API key is entered into the Server's .env file, then you should see our demo Streaming Avatar (Monica!) appear. 

After you see Monica appear on the screen, you can enter text into the input field with 'Type something to say' written, and then click the 'Speak' button. The Streaming Avatar will say the text you enter.

If you want to see a different Avatar or try a different voice, you can close the session and enter the IDs and then 'start' the session again. Please see below for information on where to retrieve different Avatar and voice IDs that you can use.

### Connecting to OpenAI

A common use case for a Streaming Avatar is to use it as the 'face' of an LLM that users can interact with. In this demo we have included functionality to showcase this by both accepting user input via voice (using OpenAI's Whisper library) and also sending that input to an OpenAI LLM model (using their Chat Completions endpoint).

Both of these features of this demo require an OpenAI API Key. If you do not have a paid OpenAI account, you can learn more on their website: [https://openai.com/index/openai-api/]

Without an OpenAI API Key, this functionality will not work, and the Streaming Avatar will only be able to repeat text input that you provide, and not demonstrate being the 'face' of an LLM. Regardless, this demo is meant to demonstrate what kinds of apps and experiences you can build with our Streaming Avatar SDK, so you can code your own connection to a different LLM if you so choose.

To add your Open AI API Key, go to the 'Client' folder, open 'App.tsx', and put in your OpenAI API key where indicated. 

### How does the integration with OpenAI / ChatGPT work?

In this demo, we are calling the Chat Completions API from OpenAI in order to come up with some response to user input. You can see the relevant code in client/app.tsx.

You can see that there are two 'messages' sent here in the call to the gpt-4o model. One has the Role parameter set to 'system', and the the other is a message with the role 'user'. 

In the 'system' message, you can replace the 'content' parameter with whatever 'knowledge base' or context that you would like the GPT-4o model to reply to the user's input with. 

You can explore this API and the different parameters and models available here: [https://platform.openai.com/docs/guides/text-generation/chat-completions-api]

### Which Avatars can I use with this project?

By default, there are several Public Avatars that can be used in Streaming. (AKA Streaming Avatars.) You can find the Avatar IDs for these Public Avatars by navigating to [app.heygen.com/streaming-avatar](https://app.heygen.com/streaming-avatar) and clicking 'Select Avatar' and copying the avatar id.

In order to use a private Avatar created under your own account in Streaming, it must be upgraded to be a Streaming Avatar. Only 1. Finetune Instant Avatars and 2. Studio Avatars are able to be upgraded to Streaming Avatars. This upgrade is a one-time fee and can be purchased by navigating to [app.heygen.com/streaming-avatar] and clicking 'Select Avatar'.

Please note that Photo Avatars are not compatible with Streaming and cannot be used.

### Which voices can I use with my Streaming Avatar?

Most of HeyGen's AI Voices can be used with the Streaming API. To find the Voice IDs that you can use, please use the List Voices v2 endpoint from HeyGen: [https://docs.heygen.com/reference/list-voices-v2]

Please note that for voices that support Emotions, such as Christine and Tarquin, you need to pass in the Emotion string in the Voice Setting parameter: [https://docs.heygen.com/reference/new-session-copy#voicesetting]

You can also set the speed at which the Streaming Avatar speaks by passing in a Rate in the Voice Setting.

### Other Features

We have added callbacks for 'Start' and 'Stop' talking, so that you can take some action whenever the Streaming Avatar starts or stops speaking.

We have also added Interruption functionality to the SDK. This enables you to interrupt the Avatar mid-sentence, for example if the user does not want to keep hearing the Avatar's speech.

### Where can I read more about enterprise-level usage of the Streaming API?

Please read our Streaming Avatar 101 article for more information on pricing and how to increase your concurrent session limit: https://help.heygen.com/en/articles/9182113-streaming-avatar-101-your-ultimate-guide
```

---

### package.json

```json
{
    "name": "heygen-streaming-avatar-typescript-demo",
    "version": "1.0.0",
    "scripts": {
        "postinstall": "npm install --prefix client && npm install --prefix server",
        "start": "concurrently \"npm run server\" \"npm run client\"",
        "client": "cd client && npm start",
        "server": "cd server && npm start"
    },
    "devDependencies": {
      "concurrently": "^6.0.0",
      "react-app-rewired": "^2.1.8",
      "path-browserify": "^1.0.1",
      "os-browserify": "^0.3.0",
      "crypto-browserify": "^3.12.0"
    },
    "dependencies": {
      "concurrently": "^6.0.0",
      "react-app-rewired": "^2.1.8",
      "path-browserify": "^1.0.1",
      "os-browserify": "^0.3.0",
      "crypto-browserify": "^3.12.0"
    }
}
```

---

### config-overrides.js

```javascript
const path = require('path-browserify');
const os = require('os-browserify/browser');
const crypto = require('crypto-browserify');

module.exports = function override(config) {
  config.resolve.fallback = {
    ...config.resolve.fallback,
    path: path,
    os: os,
    crypto: crypto,
  };
  return config;
};
```

---

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noFallthroughCasesInSwitch": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": [
    "src"
  ]
}
```

---

## Public Directory

### public/index.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="%PUBLIC_URL%/favicon.ico" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta
      name="description"
      content="Web site created using create-react-app"
    />
    <link rel="apple-touch-icon" href="%PUBLIC_URL%/logo192.png" />
    <!--
      manifest.json provides metadata used when your web app is installed on a
      user's mobile device or desktop. See https://developers.google.com/web/fundamentals/web-app-manifest/
    -->
    <link rel="manifest" href="%PUBLIC_URL%/manifest.json" />
    <!--
      Notice the use of %PUBLIC_URL% in the tags above.
      It will be replaced with the URL of the `public` folder during the build.
      Only files inside the `public` folder can be referenced from the HTML.

      Unlike "/favicon.ico" or "favicon.ico", "%PUBLIC_URL%/favicon.ico" will
      work correctly both with client-side routing and a non-root public URL.
      Learn how to configure a non-root public URL by running `npm run build`.
    -->
    <title>React App</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
    <!--
      This HTML file is a template.
      If you open it directly in the browser, you will see an empty page.

      You can add webfonts, meta tags, or analytics to this file.
      The build step will place the bundled scripts into the <body> tag.

      To begin the development, run `npm start` or `yarn start`.
      To create a production bundle, use `npm run build` or `yarn build`.
    -->
  </body>
</html>
```

---

### public/manifest.json

```json
{
  "short_name": "Heygen Streaming Avatar",
  "name": "Heygen Streaming Avatar Demo",
  "start_url": ".",
  "display": "standalone",
  "theme_color": "#000000",
  "background_color": "#ffffff"
}
```

---

## Source Directory

### src/index.tsx

```typescript
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';

const root = ReactDOM.createRoot(
  document.getElementById('root') as HTMLElement
);
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

---

### src/index.css

```css
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

code {
  font-family: source-code-pro, Menlo, Monaco, Consolas, 'Courier New',
    monospace;
}

button {
  background-color: #7559ff;
  color: #e4e1ee;
  font-size: large;
  border: none;
  padding-left: 20px;
  padding-right: 20px;
  padding-top: 15px;
  padding-bottom: 15px;
  border-radius: 10px;
}
```

---

### src/App.tsx

```typescript
/**
 * Very basic react demo of how to use the HeyGen Streaming Avatar SDK
 */
import { useEffect, useRef, useState } from 'react';
import { Configuration, NewSessionData, StreamingAvatarApi } from '@heygen/streaming-avatar';
import './App.css';

function App() {
  const [stream, setStream] = useState<MediaStream>();
  const [debug, setDebug] = useState<string>();
  const avatar = useRef<StreamingAvatarApi | null>(null);

  const [text, setText] = useState<string>("");
  const [avatarId, setAvatarId] = useState<string>("");
  const [voiceId, setVoiceId] = useState<string>("");

  const [data, setData] = useState<NewSessionData>();
  const mediaStream = useRef<HTMLVideoElement>(null);

  useEffect(() => {

    const startTalkCallback = (e: any) => {
      console.log("Avatar started talking", e);
    };

    const stopTalkCallback = (e: any) => {
      console.log("Avatar stopped talking", e);
    };

    if (!avatar.current) {
      avatar.current = new StreamingAvatarApi(
        new Configuration({ accessToken: 'ACCESS_TOKEN' })
      );
      avatar.current.addEventHandler("avatar_start_talking", startTalkCallback);
      avatar.current.addEventHandler("avatar_stop_talking", stopTalkCallback);
    }

    return () => {
      if (avatar.current) {
        avatar.current.removeEventHandler("avatar_start_talking", startTalkCallback);
        avatar.current.removeEventHandler("avatar_stop_talking", stopTalkCallback);
      }
    };
  }, []); // Empty dependency array means this effect runs only once when the component mounts

  async function grab() {
    try {
      const res = await avatar.current!.createStartAvatar(
        {
          newSessionRequest: {
            quality: "low",
            avatarName: avatarId,
            voice: { voiceId: voiceId }
          }
        },
        setDebug
      );
      setData(res);
      setStream(avatar.current!.mediaStream);
    } catch (error) {

    }
  };

  async function stop() {
    await avatar.current?.stopAvatar({ stopSessionRequest: { sessionId: data?.sessionId } }, setDebug);
  }

  useEffect(() => {
    if (stream && mediaStream.current) {
      mediaStream.current.srcObject = stream;
      mediaStream.current.onloadedmetadata = () => {
        mediaStream.current!.play();
        setDebug("Playing");
      };
    }
  }, [stream]);

  async function handleSpeak() {
    await avatar.current?.speak({ taskRequest: { text: text, sessionId: data?.sessionId } }).catch((e) => {
      setDebug(e.message);
    });
  }

  return (
    <div className="HeyGenStreamingAvatar">
      <header className="App-header">
        <p>{debug}</p>
        <div className="LabelPair">
          <label>Avatar ID </label>
          <input className="InputField2" placeholder='Avatar ID' value={avatarId} onChange={(v) => setAvatarId(v.target.value)} />
        </div>
        <div className="LabelPair">
          <label>Voice ID</label>
          <input className="InputField2" placeholder='Voice ID' value={voiceId} onChange={(v) => setVoiceId(v.target.value)} />
        </div>
        <div className="Actions">
          <input className="InputField" placeholder='Type something for the avatar to say' value={text} onChange={(v) => setText(v.target.value)} />
          <button onClick={handleSpeak}>Speak</button>
          <button onClick={grab}>Start</button>
          <button onClick={stop}>Stop</button>
        </div>
        <div className="MediaPlayer">
          <video playsInline autoPlay width={500} ref={mediaStream}></video>
        </div>
      </header>
    </div>
  );
}

export default App;
```

---

### src/App.css

```css
.HeyGenStreamingAvatar {
  text-align: center;
}

@media (prefers-reduced-motion: no-preference) {
  .App-logo {
    animation: App-logo-spin infinite 20s linear;
  }
}

.App-header {
  background-color: #282c34;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  font-size: calc(10px + 2vmin);
  color: white;
}

.App-link {
  color: #61dafb;
}

@keyframes App-logo-spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.MediaPlayer{
  width: 80%;
  height: 100%;
  background-color: black;
  margin-top: 50px;
}

.Actions{
  display: flex;
  flex-direction: row;
  gap: 10px;
  margin: 10px;
}

.InputField{
  margin: 10px;
  width: 400px;
}

.InputField2 {
  margin-left: 10px;
  height: 20px;
  width: 400px;
}

.LabelPair{
  height: 50px;
  display: row;
  flex-direction: row;
  align-items: start;
}
```

---

### src/react-app-env.d.ts

```typescript
/// <reference types="react-scripts" />
```

---

## Client Directory

### Client/package.json

```json
{
  "name": "my-app",
  "version": "0.1.0",
  "private": true,
  "dependencies": {
    "@heygen/streaming-avatar": "^1.0.11",
    "@types/node": "^16.18.96",
    "@types/react": "^18.3.1",
    "@types/react-dom": "^18.3.0",
    "openai": "^4.51.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-scripts": "5.0.1",
    "typescript": "^4.9.5"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build"
  },
  "eslintConfig": {
    "extends": [
      "react-app",
      "react-app/jest"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
```

---

### Client/tsconfig.json

```json
{
  "compilerOptions": {
    "target": "es5",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noFallthroughCasesInSwitch": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": [
    "src"
  ]
}
```

---

### Client/public/index.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="%PUBLIC_URL%/favicon.ico" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta
      name="description"
      content="Web site created using create-react-app"
    />
    <link rel="apple-touch-icon" href="%PUBLIC_URL%/logo192.png" />
    <!--
      manifest.json provides metadata used when your web app is installed on a
      user's mobile device or desktop. See https://developers.google.com/web/fundamentals/web-app-manifest/
    -->
    <link rel="manifest" href="%PUBLIC_URL%/manifest.json" />
    <!--
      Notice the use of %PUBLIC_URL% in the tags above.
      It will be replaced with the URL of the `public` folder during the build.
      Only files inside the `public` folder can be referenced from the HTML.

      Unlike "/favicon.ico" or "favicon.ico", "%PUBLIC_URL%/favicon.ico" will
      work correctly both with client-side routing and a non-root public URL.
      Learn how to configure a non-root public URL by running `npm run build`.
    -->
    <title>React App</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
    <!--
      This HTML file is a template.
      If you open it directly in the browser, you will see an empty page.

      You can add webfonts, meta tags, or analytics to this file.
      The build step will place the bundled scripts into the <body> tag.

      To begin the development, run `npm start` or `yarn start`.
      To create a production bundle, use `npm run build` or `yarn build`.
    -->
  </body>
</html>
```

---

### Client/public/manifest.json

```json
{
  "short_name": "Heygen Streaming Avatar",
  "name": "Heygen Streaming Avatar Demo",
  "start_url": ".",
  "display": "standalone",
  "theme_color": "#000000",
  "background_color": "#ffffff"
}
```

---

### Client/src/index.tsx

```typescript
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';

const root = ReactDOM.createRoot(
  document.getElementById('root') as HTMLElement
);
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

---

### Client/src/index.css

```css
body {
  margin: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

code {
  font-family: source-code-pro, Menlo, Monaco, Consolas, 'Courier New',
    monospace;
}

button {
  background-color: #7559ff;
  color: #e4e1ee;
  font-size: large;
  border: none;
  padding-left: 20px;
  padding-right: 20px;
  padding-top: 15px;
  padding-bottom: 15px;
  border-radius: 10px;
}
```

---

### Client/src/App.tsx

```typescript
import {useEffect, useRef, useState} from 'react';
import { Configuration, NewSessionData, StreamingAvatarApi } from '@heygen/streaming-avatar';
import './App.css';
import OpenAI from 'openai';
import {CanvasRender} from "./components/canvas-render";

//Enter your OpenAI key here
const openaiApiKey = ""

// Set up OpenAI w/ API Key
const openai = new OpenAI({
  apiKey: openaiApiKey, 
  dangerouslyAllowBrowser: true 
});

function App() {
  const [stream, setStream] = useState<MediaStream>();
  const [debug, setDebug] = useState<string>();
  const [text, setText] = useState<string>("");
  const [chatGPTText, setChatGPTText] = useState<string>("");
  const [avatarId, setAvatarId] = useState<string>("");
  const [voiceId, setVoiceId] = useState<string>("");
  const [data, setData] = useState<NewSessionData>();
  const [initialized, setInitialized] = useState(false); // Track initialization
  const [recording, setRecording] = useState(false); // Track recording state
  const [audioBlob, setAudioBlob] = useState<Blob | null>(null); // Store recorded audio
  const mediaStream = useRef<HTMLVideoElement>(null);
  const avatar = useRef<StreamingAvatarApi | null>(null);
  const mediaRecorder = useRef<MediaRecorder | null>(null);
  const audioChunks = useRef<Blob[]>([]);

  const [canPlay, setCanPlay] = useState(false)

  async function fetchAccessToken() {
    try {
      const response = await fetch('http://localhost:3001/get-access-token', {
        method: 'POST'
      });
      const result = await response.json();
      const token = result.token; // Access the token correctly
      console.log('Access Token:', token); // Log the token to verify
      return token;
    } catch (error) {
      console.error('Error fetching access token:', error);
      return '';
    }
  }

  async function grab() {
    await updateToken();

    if (!avatar.current) {
      setDebug('Avatar API is not initialized');
      return;
    }

    try {
      const res = await avatar.current.createStartAvatar(
        {
          newSessionRequest: {
            quality: "low",
            avatarName: avatarId,
            voice: { voiceId: voiceId }
          }
        }, setDebug);
      setData(res);
      setStream(avatar.current.mediaStream);
    } catch (error) {
      console.error('Error starting avatar session:', error);
    }
  };

  async function updateToken() {
    const newToken = await fetchAccessToken();
    console.log('Updating Access Token:', newToken); // Log token for debugging
    avatar.current = new StreamingAvatarApi(
      new Configuration({ accessToken: newToken })
    );

    const startTalkCallback = (e: any) => {
      console.log("Avatar started talking", e);
    };

    const stopTalkCallback = (e: any) => {
      console.log("Avatar stopped talking", e);
    };

    console.log('Adding event handlers:', avatar.current);
    avatar.current.addEventHandler("avatar_start_talking", startTalkCallback);
    avatar.current.addEventHandler("avatar_stop_talking", stopTalkCallback);

    setInitialized(true);
  }

  async function stop() {
    if (!initialized || !avatar.current) {
      setDebug('Avatar API not initialized');
      return;
    }
    await avatar.current.stopAvatar({ stopSessionRequest: { sessionId: data?.sessionId } }, setDebug);
  }

  async function handleSpeak() {
    if (!initialized || !avatar.current) {
      setDebug('Avatar API not initialized');
      return;
    }
    await avatar.current.speak({ taskRequest: { text: text, sessionId: data?.sessionId } }).catch((e) => {
      setDebug(e.message);
    });
  }

  async function handleInterrupt() {
    if (!initialized || !avatar.current) {
      setDebug('Avatar API not initialized');
      return;
    }
    await avatar.current?.interrupt({ interruptRequest: { sessionId: data?.sessionId } }).catch((e) => {
      setDebug(e.message);
    });
  }

  async function handleChatGPT() {

    if (!chatGPTText) {
      setDebug('Please enter text to send to ChatGPT');
      return;
    }

    try {
      const response = await openai.chat.completions.create({  //Send the user input to ChatGPT
        model: "gpt-4o",
        messages: [{ role: "system", content: "You are a helpful assistant." },
                   { role: "user", content: chatGPTText }],
      });

      const chatGPTResponse = String(response.choices[0].message.content);
      console.log('ChatGPT Response:', chatGPTResponse);

      if (!initialized || !avatar.current) {
        setDebug('Avatar API not initialized');
        return;
      }

      //send the ChatGPT response to the Streaming Avatar
      await avatar.current.speak({ taskRequest: { text: chatGPTResponse, sessionId: data?.sessionId } }).catch((e) => {
        setDebug(e.message);
      });

    } catch (error) {
      console.error('Error communicating with ChatGPT:', error);
    }
  }

  useEffect(() => {
    async function init() {
      const newToken = await fetchAccessToken();
      console.log('Initializing with Access Token:', newToken); // Log token for debugging
      avatar.current = new StreamingAvatarApi(
        new Configuration({ accessToken: newToken, jitterBuffer: 200 })
      );
      setInitialized(true); // Set initialized to true
    };
    init();
  }, []);

  useEffect(() => {
    if (stream && mediaStream.current) {
      mediaStream.current.srcObject = stream;
      mediaStream.current.onloadedmetadata = () => {
        mediaStream.current!.play();
        setDebug("Playing");
      }
    }
  }, [mediaStream, stream]);

  const startRecording = () => {
    navigator.mediaDevices.getUserMedia({ audio: true })
      .then(stream => {
        mediaRecorder.current = new MediaRecorder(stream);
        mediaRecorder.current.ondataavailable = event => {
          audioChunks.current.push(event.data);
        };
        mediaRecorder.current.onstop = () => {
          const audioBlob = new Blob(audioChunks.current, { type: 'audio/wav' });
          setAudioBlob(audioBlob);
          audioChunks.current = [];
          transcribeAudio(audioBlob);
        };
        mediaRecorder.current.start();
        setRecording(true);
      })
      .catch(error => {
        console.error('Error accessing microphone:', error);
      });
  };

  const stopRecording = () => {
    if (mediaRecorder.current) {
      mediaRecorder.current.stop();
      setRecording(false);
    }
  };

  const transcribeAudio = async (audioBlob: Blob) => {
    try {
      // Convert Blob to File
      const audioFile = new File([audioBlob], "recording.wav", { type: 'audio/wav' });

      const response = await openai.audio.transcriptions.create({
        model: "whisper-1",
        file: audioFile
      });
      const transcription = response.text;
      console.log('Transcription:', transcription);
      setChatGPTText(transcription);
      console.log(chatGPTText);
    } catch (error) {
      console.error('Error transcribing audio:', error);
    }
  };

  return (
    <div className="HeyGenStreamingAvatar">
      <header className="App-header">
        <p>
          {debug}
        </p>
        <div className="LabelPair">
          <label>Avatar ID </label>
          <input className="InputField2" placeholder='Avatar ID' value={avatarId} onChange={(v) => setAvatarId(v.target.value)} />
        </div>
        <div className="LabelPair">
          <label>Voice ID</label>
          <input className="InputField2" placeholder='Voice ID' value={voiceId} onChange={(v) => setVoiceId(v.target.value)} />
        </div>
        <div className="Actions">
          <input className="InputField" placeholder='Type something for the avatar to say' value={text} onChange={(v) => setText(v.target.value)} />
          <button onClick={grab}>Start</button>
          <button onClick={handleSpeak}>Speak</button>
          <button onClick={handleInterrupt}>Interrupt task</button>
          <button onClick={stop}>Stop</button>
          
        </div>
        <div className="Actions">
          <input className="InputField" placeholder='Send text to ChatGPT' value={chatGPTText} onChange={(v) => setChatGPTText(v.target.value)} />
          <button onClick={handleChatGPT}>Talk to ChatGPT</button>
          <button onClick={recording ? stopRecording : startRecording}>
            {recording ? 'Stop Recording' : 'Start Recording'}
          </button>
        </div>
        <div className='MediaPlayer'>
          <video playsInline autoPlay width={300} ref={mediaStream} onCanPlay={() => {
            setCanPlay(true)
          }} />
          {canPlay && <CanvasRender videoRef={mediaStream} />}
        </div>
      </header>
    </div>
  );
}

export default App;
```

---

### Client/src/App.css

```css
.HeyGenStreamingAvatar {
  text-align: center;
}

@media (prefers-reduced-motion: no-preference) {
  .App-logo {
    animation: App-logo-spin infinite 20s linear;
  }
}

.App-header {
  background-color: #282c34;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  font-size: calc(10px + 2vmin);
  color: white;
}

.App-link {
  color: #61dafb;
}

@keyframes App-logo-spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.MediaPlayer{
  display: flex;
  width: 800px;
  height: 300px;
  justify-content: space-between;
  margin-top: 50px;
}

.Actions{
  display: flex;
  flex-direction: row;
  gap: 10px;
  margin: 10px;
}

.InputField{
  margin: 10px;
  width: 400px;
}

.InputField2 {
  margin-left: 10px;
  height: 20px;
  width: 400px;
}

.LabelPair{
  height: 50px;
  display: row;
  flex-direction: row;
  align-items: start;
}
```

---

### Client/src/react-app-env.d.ts

```typescript
/// <reference types="react-scripts" />
```

---

### Client/src/components/canvas-render.tsx

```typescript
import React, {useEffect, useRef} from 'react';
import styles from './styles.module.css'

type CanvasRenderProps = {
  style?: React.CSSProperties;
  videoRef: React.RefObject<HTMLVideoElement>;
};

export function CanvasRender(props: CanvasRenderProps) {
  const { videoRef, style } = props;
  const refCanvas = useRef<HTMLCanvasElement>(null);

  useEffect(() => {
    if (!refCanvas.current) return;
    if (!videoRef.current) return;

    // Set the canvas size to be the same as the video size
    refCanvas.current.width = videoRef.current.videoWidth;
    refCanvas.current.height = videoRef.current.videoHeight;
    const ctx = refCanvas.current?.getContext('2d');
    let show = true;

    function processFrame() {
      if (!refCanvas.current) return;
      if (!videoRef.current) return;
      if (!ctx) return;
      if (!show) return;

      // Draw the current frame of the video on the canvas
      ctx.drawImage(videoRef.current, 0, 0, refCanvas.current.width, refCanvas.current.height);
      ctx.getContextAttributes().willReadFrequently = true;
      // Get image data from canvas
      const imageData = ctx.getImageData(0, 0, refCanvas.current.width, refCanvas.current.height);
      const data = imageData.data;

      // Process image data, remove green background
      for (let i = 0; i < data.length; i += 4) {
        const red = data[i];
        const green = data[i + 1];
        const blue = data[i + 2];

        // Determine whether it is green, can be adjusted according to actual scenario
        if (green > 90 && red < 90 && blue < 90) {
          // Set the green background to transparent
          data[i + 3] = 0;
        }
      }

      // Put the processed image data back into the canvas
      ctx.putImageData(imageData, 0, 0);

      // Continue processing the next frame
      requestAnimationFrame(processFrame);
    }

    // Start processing video frames
    processFrame();

    return () => {
      show = false;
    };
  }, [videoRef]);

  return <canvas className={styles.wrap} style={style} ref={refCanvas} />;
}
```

---

### Client/src/components/styles.module.css

```css
.wrap {
    width: 300px;
}
```

---

## Server Directory

### Server/package.json

```json
{
  "name": "secure-api-server",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "axios": "^1.7.2",
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.19.2"
  }
}
```

---

### Server/server.js

```javascript
require('dotenv').config();
const express = require('express');
const axios = require('axios');
const cors = require('cors');
const app = express();
const port = 3001;

const API_KEY = process.env.API_KEY; // Read the API key from environment variables

app.use(cors()); // Enable CORS

app.post('/get-access-token', async (req, res) => {
    try {
        //Ask the server for a secure Access Token
        const response = await axios.post('https://api.heygen.com/v1/streaming.create_token', {}, {
            headers: {
                'x-api-key': API_KEY
            }
        });
        res.json({token: response.data.data.token}); // Return the token in the expected structure
    } catch (error) {
        console.error('Error retrieving access token:', error);
        res.status(500).json({ error: 'Failed to retrieve access token' });
    }
});


app.listen(port, () => {
    console.log(`Server is running on http://localhost:${port}`);
});
```

---

### Server/.env

```
API_KEY=PLACEHOLDER-API-KEY
```

---

## End of Repository Snapshot

This snapshot was created on 2026-01-05 and contains all source code, configuration files, and documentation from the StreamingAvatarTSDemo repository.

**Total Files Included:** 26 files
- Configuration files: 8
- TypeScript/JavaScript files: 8
- CSS files: 5
- HTML files: 2
- Documentation: 1
- Environment files: 1
- Type definition files: 2

**Note:** This snapshot excludes:
- node_modules directories
- package-lock.json files
- Binary files (.DS_Store)
- Build artifacts
- Git metadata
