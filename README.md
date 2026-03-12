# Displayify

A small hardware project that displays the song currently playing on your Spotify account.  
It connects to the Spotify Web API and shows information like the track name, artist, and album artwork on a small display.

---

## Features

- Displays the **currently playing Spotify track**
- Shows **song title and artist**
- Displays **album artwork**
- Updates in **real time**
- Runs on a small microcontroller device

---

## How it Works

The device connects to WiFi and authenticates with your Spotify account using the Spotify Web API.

It periodically checks your playback state and retrieves information about the current track, including:

- Song title  
- Artist name  
- Album artwork  

This information is then rendered on the display so you can see what is playing without opening Spotify.

---

## Hardware

- Microcontroller (ESP32 or similar)
- Small display (OLED or LCD)
- USB power source or battery
- Jumper wires

Exact components may vary depending on the version you build.

---

## Software

This project uses:

- **Spotify Web API** for music data
- **WiFi libraries** to connect to the internet
- **Display libraries** to render text and images

---

## Setup

### 1. Create a Spotify Developer App

1. Go to the Spotify Developer Dashboard
2. Create a new application
3. Copy your **Client ID** and **Client Secret**

---

### 2. Configure Credentials

Add your credentials to the configuration file:

```env
SPOTIFY_CLIENT_ID=your_client_id
SPOTIFY_CLIENT_SECRET=your_client_secret
WIFI_SSID=your_wifi_name
WIFI_PASSWORD=your_wifi_password
```

### 3. Upload the Code

Flash the code to your microcontroller using Arduino IDE

### 4. Power the Device

Once powered on and connected to WiFi, the display will automatically show the currently playing Spotify track.
