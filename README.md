# 📸 Fieldnotes — Fujifilm X-S10 Photography Companion

<div align="center">

### Your Personal Photography Assistant

**Understand Your Camera • Master Your Settings • Capture Better Moments**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Version](https://img.shields.io/badge/Version-2.0-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Ready_for_Deployment-success?style=for-the-badge)
![Responsive](https://img.shields.io/badge/Mobile-Responsive-blue?style=for-the-badge)

A lightweight, interactive and mobile-friendly photography companion designed for Fujifilm X-S10 users.

</div>

---

## 📖 Table of Contents

- [Project Overview](#-project-overview)
- [Project Motivation](#-project-motivation)
- [Camera Equipment](#-camera-equipment)
- [Key Features](#-key-features)
- [Time-Based Photography Settings](#-time-based-photography-settings)
- [Subject-Based Photography](#-subject-based-photography)
- [Automatic ISO Profiles](#-automatic-iso-profiles)
- [Weather Integration](#-weather-integration)
- [Astrophotography](#-astrophotography)
- [Moon Photography](#-moon-photography)
- [Understanding Camera Settings](#-understanding-camera-settings)
- [Technology Stack](#-technology-stack)
- [Installation](#-installation)
- [Deployment](#-deployment)
- [Privacy](#-privacy)
- [Future Improvements](#-future-improvements)
- [References](#-references)
- [Author](#-author)

---

## 🌟 Project Overview

Fieldnotes is a personal photography web application developed to help photographers quickly identify suitable camera settings according to lighting conditions, time of day, subject movement and the surrounding environment.

The application is primarily designed around the Fujifilm X-S10 mirrorless camera and a Viltrox portrait lens.

Photography often requires quick decisions. Lighting conditions can change within seconds, and photographers may struggle to remember the appropriate combination of ISO, aperture, shutter speed and autofocus settings.

Fieldnotes provides an accessible reference that photographers can open directly from their smartphones while shooting.

The application combines practical photography recommendations, camera control instructions, weather information and astrophotography calculations within a single interface.

The entire application runs inside a web browser without requiring a dedicated backend server or database.

---

## 🎯 Project Motivation

As a photography enthusiast, I wanted to create a personal tool that would help me understand my camera better and make faster decisions during photography sessions.

While learning photography, I frequently encountered questions such as:

- Which ISO should I use during the morning?
- What aperture provides better portrait sharpness?
- How fast should my shutter speed be?
- What settings should I use under direct sunlight?
- How can I capture better photographs at night?
- How can I photograph stars without visible star trails?
- What settings should I use for moving subjects?
- How can I improve background separation?
- How does the weather affect photography?
- When should I use manual focus?

Searching for individual answers during a photography session can be inconvenient.

Fieldnotes was created to bring these answers together in one easily accessible application.

---

## 📷 Camera Equipment

### Camera Body

| Specification | Details |
|---|---|
| Camera | Fujifilm X-S10 |
| Camera Type | Mirrorless Digital Camera |
| Sensor | APS-C X-Trans CMOS 4 |
| Resolution | 26.1 Megapixels |
| Sensor Dimensions | 23.5 × 15.6 mm |
| Lens Mount | Fujifilm X Mount |
| Crop Factor | Approximately 1.5× |
| Standard ISO | 160–12800 |
| Maximum Mechanical Shutter | 1/4000 s |
| Maximum Electronic Shutter | 1/32000 s |
| Image Stabilization | In-Body Image Stabilization |
| Image Formats | JPEG, RAW |

### Lens Configuration

| Specification | Details |
|---|---|
| Lens Brand | Viltrox |
| Supported Focal Lengths | 55 mm and 56 mm |
| Maximum Aperture | f/1.4 |
| Preferred Starting Aperture | f/2.8 |
| Full-Frame Equivalent at 55 mm | Approximately 82.5 mm |
| Full-Frame Equivalent at 56 mm | Approximately 84 mm |
| Primary Use | Portrait Photography |
| Additional Uses | Street, Lifestyle, Night and Astro Photography |

The application includes a focal-length selector to accommodate both 55 mm and 56 mm calculations.

Viltrox officially lists the AF 56mm f/1.4 XF model. Users should confirm the actual focal length printed on their lens barrel.

### Personal Aperture Preference

Although the lens supports f/1.4, the recommended photography presets intentionally exclude this aperture based on my personal shooting experience and sharpness preferences.

The preferred working apertures are:

- **f/2.0** — Low-light photography
- **f/2.8** — Everyday portrait photography
- **f/4.0** — Detailed portraits and outdoor photography
- **f/5.6** — Group photography and bright daylight
- **f/8.0** — Architecture, scenery and moon photography

Actual sharpness depends on the individual lens, focusing accuracy and shooting conditions.

---

## 🚀 Key Features

### 01. Interactive Photography Dashboard

A clean and responsive dashboard designed for quick access during photography sessions.

The dashboard provides:

- Interactive photography cards
- Dynamic lighting illustrations
- Camera and lens information
- Local weather information
- Current local time
- Quick access to camera settings
- Photography recommendations
- Bangla shooting tips

### 02. Time-Based Camera Settings

The application provides 12 interactive shooting cards.

Each card displays:

- Recommended aperture
- Recommended shutter speed
- Suggested ISO range
- Focus mode
- Practical photography instructions
- Bangla guidance
- Access to Auto ISO recommendations

### 03. Subject-Based Camera Settings

Users can customize their photography settings according to the subject they want to capture.

Supported subjects include:

- Portrait
- Walking subjects
- Fast action
- Group photography
- Scenery
- Stars
- Full moon

### 04. Local Weather Information

Fieldnotes integrates the Open-Meteo API to display local weather conditions directly on the dashboard.

### 05. Automatic Location Detection

The application supports browser-based geolocation with user permission.

Users can also manually search for a city.

### 06. Astrophotography Calculator

An integrated calculator estimates suitable shutter exposure times for photographing stars using a fixed tripod.

### 07. Bilingual Photography Instructions

The application combines English camera terminology with practical shooting tips in Bangla.

### 08. Responsive Design

The interface adapts to different screen sizes, including:

- Smartphones
- Tablets
- Laptops
- Desktop computers

### 09. Offline Photography Reference

A downloaded HTML copy allows users to access camera settings and photography instructions without an active internet connection.

Weather updates and city searches require internet access.

### 10. Local Storage

The application remembers selected preferences using browser local storage.

---

## 🕐 Time-Based Photography Settings

The following table represents the manual portrait presets available in the application.

| Time | Lighting Condition | Aperture | ISO | Shutter Speed |
|---|---|---|---|---|
| 5–6 AM | Dawn | f/2 | 800–1600 | 1/160 |
| 6–8 AM | Early Morning | f/2.8 | 200–800 | 1/250 |
| 8–10 AM | Morning | f/2.8 | 160–400 | 1/1000 |
| 10 AM–12 PM | Late Morning | f/4 | 160 | 1/2000 |
| 12–3 PM | Midday | f/5.6 | 160 | 1/1250 |
| 3–4 PM | Afternoon | f/4 | 160–250 | 1/1000 |
| 4–5 PM | Late Afternoon | f/2.8 | 160–400 | 1/500 |
| Before Sunset | Golden Hour | f/2.8 | 200–800 | 1/250 |
| After Sunset | Evening | f/2 | 800–1600 | 1/160 |
| After Dark | Night | f/2 | 1600–6400 | 1/125 |
| Daytime | Cloudy Weather | f/2.8 | 200–800 | 1/500 |
| Any Time | Indoor | f/2.8 | 800–3200 | 1/160 |

### Important Exposure Guidelines

These settings are recommended starting points.

Actual exposure depends on:

- Available natural light
- Cloud coverage
- Subject movement
- Artificial lighting
- Background brightness
- Shooting direction
- Environmental conditions

Always check the camera's exposure meter, histogram and test photographs before finalizing the settings.

---

## 👤 Subject-Based Photography

### Portrait Photography

Recommended starting configuration for a stationary subject.

| Setting | Value |
|---|---|
| Camera Mode | Aperture Priority |
| Aperture | f/2.8 |
| ISO | Auto ISO |
| Shutter Target | 1/250 s or faster |
| Focus Mode | AF-S |
| Eye Detection | Eye Auto |
| Stabilization | On when handheld |

### Walking Subjects

| Setting | Value |
|---|---|
| Camera Mode | Manual with Auto ISO |
| Aperture | f/2.8–f/4 |
| Shutter Speed | 1/500 s |
| Focus Mode | AF-C |
| Eye Detection | Eye Auto |

### Fast Action Photography

| Setting | Value |
|---|---|
| Camera Mode | Manual with Auto ISO |
| Aperture | f/2.8–f/4 |
| Shutter Speed | 1/1000 s or faster |
| Focus Mode | AF-C |
| Focus Area | Zone AF |
| Shooting Technique | Short Burst |

### Group Photography

| Setting | Value |
|---|---|
| Camera Mode | Aperture Priority |
| Aperture | f/4–f/5.6 |
| Shutter Target | 1/250 s |
| Focus Mode | AF-S |
| Focus Area | Single Point |

### Scenery Photography

| Setting | Value |
|---|---|
| Camera Mode | Aperture Priority |
| Aperture | f/4–f/8 |
| Shutter Target | 1/125 s handheld |
| Focus Mode | AF-S |
| ISO | Lowest suitable ISO |

---

## ⚙️ Automatic ISO Profiles

Fieldnotes recommends three custom Auto ISO profiles for the Fujifilm X-S10.

| Configuration | AUTO 1 | AUTO 2 | AUTO 3 |
|---|---|---|---|
| Default ISO | 160 | 160 | 160 |
| Maximum ISO | 800 | 3200 | 6400 |
| Minimum Shutter | 1/250 | 1/250 | 1/125 |
| Recommended Use | Daylight | General Photography | Low Light |

### AUTO 1 — Daylight

Suitable for:

- Bright outdoor photography
- Daytime portraits
- Architecture
- Street photography

### AUTO 2 — General Photography

Suitable for:

- Morning photography
- Afternoon photography
- Cloudy environments
- Golden hour
- Changing lighting conditions

### AUTO 3 — Low Light

Suitable for:

- Evening photography
- Night portraits
- Indoor photography
- Dimly lit environments

In aperture priority mode, the camera may select a shutter speed below the configured minimum when ISO reaches its maximum available value.

Photographers should always monitor the actual shutter speed displayed on the camera.

---

## 🌦️ Weather Integration

Fieldnotes integrates the Open-Meteo weather service to provide environmental information that can help photographers plan their photography sessions.

### Available Weather Information

| Feature | Availability |
|---|---|
| Current Temperature | ✅ |
| Weather Condition | ✅ |
| Cloud Coverage | ✅ |
| Wind Speed | ✅ |
| Sunrise Time | ✅ |
| Sunset Time | ✅ |
| Local Time | ✅ |
| GPS Location | ✅ |
| Manual City Search | ✅ |
| Automatic Weather Refresh | ✅ |

### Weather Refresh System

The weather information refreshes every 15 minutes while the website is visible.

Users can also manually refresh the weather information.

### Location Management

The application supports three location options.

1. Default location — Dhaka, Bangladesh
2. Device location through browser permission
3. Manual city search

### Weather API

- [Open-Meteo Weather API](https://open-meteo.com/)
- [Weather API Documentation](https://open-meteo.com/en/docs)
- [Geocoding API](https://open-meteo.com/en/docs/geocoding-api)

The current implementation uses public API endpoints without an embedded API key.

Weather information provides additional shooting context. Camera exposure still needs to be evaluated according to the actual light reaching the subject.

---

## 🌌 Astrophotography

Fieldnotes includes a dedicated astrophotography section for capturing stars and selected regions of the night sky.

### Recommended Star Photography Settings

| Setting | Value |
|---|---|
| Camera Mode | Manual |
| Aperture | f/2 |
| ISO | 3200 |
| Initial Shutter Speed | 2 Seconds |
| White Balance | Approximately 3800K |
| Focus Mode | Manual Focus |
| Image Quality | RAW |
| Stabilization | Off on a locked tripod |
| Self-Timer | 2 Seconds |
| Tripod | Recommended |

### NPF Rule Calculator

The astrophotography calculator uses a simplified NPF formula to estimate the exposure time before visible star trailing becomes a concern.

#### Formula

```text
Exposure Time = (35 × N + 30 × P) / F
```

Where:

- N = Aperture f-number
- P = Sensor pixel pitch in micrometers
- F = Actual focal length in millimeters

#### Fujifilm X-S10 Pixel Pitch

```text
Sensor Width = 23.5 mm
Image Width = 6240 pixels

Pixel Pitch = 23500 / 6240

Pixel Pitch ≈ 3.77 µm
```

#### Example Calculation

Using a 55 mm lens at f/2:

```text
Exposure Time = (35 × 2 + 30 × 3.77) / 55

Exposure Time = (70 + 113.1) / 55

Exposure Time ≈ 3.33 seconds
```

The application recommends a conservative starting exposure of approximately 2 seconds for this configuration.

The actual acceptable exposure time depends on sky direction, image magnification and the photographer's tolerance for star trailing.

### Astrophotography Workflow

1. Find a dark location away from strong city lights.
2. Mount the camera on a stable tripod.
3. Select Manual Mode.
4. Set the aperture to f/2.
5. Set ISO to 3200.
6. Start with a 2-second exposure.
7. Enable Manual Focus.
8. Magnify a bright star.
9. Adjust the focus until the star becomes a small point.
10. Capture a test photograph.
11. Inspect the photograph at 100% magnification.
12. Adjust the exposure and focus if necessary.

For improved noise performance, photographers can capture multiple RAW exposures and process them using image-stacking software.

---

## 🌕 Moon Photography

The application includes a dedicated bright full moon photography preset.

| Setting | Value |
|---|---|
| Camera Mode | Manual |
| Aperture | f/8 |
| ISO | 200 |
| Shutter Speed | 1/500 s |
| Focus | Manual |
| Image Format | RAW |
| Tripod | Recommended |
| Timer | 2 Seconds |

The moon is illuminated by sunlight and can be much brighter than the surrounding night sky.

Using a long exposure may cause the lunar surface to become overexposed.

A 55–56 mm lens captures a relatively small moon within the frame. Including buildings, trees or a distant skyline can improve the composition.

---

## 📚 Understanding Camera Settings

### Aperture

Aperture controls the size of the opening through which light enters the camera.

It influences exposure, depth of field and background separation.

| Aperture | Recommended Application |
|---|---|
| f/2 | Low-light photography |
| f/2.8 | Portrait photography |
| f/4 | Detailed portraits |
| f/5.6 | Group photography |
| f/8 | Scenery and architecture |
| f/11 | Greater depth of field when required |

### ISO

ISO influences the brightness of the recorded image for a given exposure.

Higher ISO can help maintain faster shutter speeds in low-light environments, although visible noise may increase.

| ISO | Typical Application |
|---|---|
| 160 | Bright daylight |
| 200–400 | Morning and outdoor photography |
| 800 | Cloudy conditions and indoor light |
| 1600 | Evening photography |
| 3200 | Night photography |
| 6400 | Very low-light situations |
| 12800 | Challenging low-light conditions |

### Shutter Speed

Shutter speed controls the duration of the exposure.

| Shutter Speed | Typical Application |
|---|---|
| 1/4000 | Bright sunlight and fast movement |
| 1/2000 | Sports and rapid movement |
| 1/1000 | Action photography |
| 1/500 | Walking subjects |
| 1/250 | General portraits |
| 1/125 | Stationary portraits |
| 1/60 | Still subjects with stabilization |
| 1–3 seconds | Selected night and star photography |

### Exposure Triangle

Three main settings work together to control photographic exposure.

```text
Aperture
Shutter Speed
ISO
```

Understanding the relationship between these settings allows photographers to balance brightness, motion blur, depth of field and image noise.

---

## 🎨 Fujifilm Film Simulations

The camera guide includes recommendations for Fujifilm film simulations.

| Film Simulation | Suggested Use |
|---|---|
| PROVIA / Standard | Everyday photography |
| ASTIA / Soft | Portrait photography |
| Classic Chrome | Street and documentary photography |

Film simulation selection depends on the photographer's creative preferences.

The application also provides guidance on:

- White balance
- RAW photography
- JPEG image quality
- Dynamic range
- Exposure compensation
- Colour temperature

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layout |
| JavaScript ES6+ | Application logic |
| Inline SVG | Dynamic illustrations and icons |
| Open-Meteo API | Weather information |
| Open-Meteo Geocoding API | City search |
| Geolocation API | Device location |
| Local Storage API | Saving preferences |
| Fetch API | External data requests |
| GitHub | Version control and source hosting |
| Render | Planned static website hosting |

### Application Architecture

The application follows a lightweight client-side architecture.

All photography calculations, interface interactions and preset recommendations run directly in the browser.

External services are used for weather information and location searches.

### Technical Advantages

- No application backend required
- No database required
- No package installation required
- No JavaScript framework required
- No compilation process required
- No embedded API credentials
- Lightweight project structure
- Easy maintenance
- Simple static deployment

---

## 📁 Project Structure

```text
Fujifilm-X-S10-Fieldnotes/
├── index.html
└── README.md
```

### index.html

Contains the complete application, including:

- HTML structure
- Embedded CSS
- JavaScript functionality
- Photography presets
- Weather integration
- SVG illustrations
- Astrophotography calculator
- Responsive layouts

### README.md

Contains project documentation, photography guidelines, installation instructions, deployment configuration and reference materials.

---

## 💻 Installation

### Method 1 — Direct Browser Access

1. Download or clone the repository.
2. Locate the index.html file.
3. Open the file in a modern web browser.
4. Start using Fieldnotes.

### Method 2 — Local Development Server

Open a terminal inside the project directory.

Run the following command using Python 3.

```bash
python -m http.server 8000
```

Open the following address in a browser.

```text
http://localhost:8000
```

### Method 3 — Visual Studio Code

1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension if required.
3. Right-click index.html.
4. Select Open with Live Server.

---

## 🌐 Deployment

Fieldnotes is designed for static website deployment using Render.

### Step 1 — Upload to GitHub

Create a GitHub repository named:

```text
Fujifilm-X-S10-Fieldnotes
```

Upload the following files to the repository root.

```text
index.html
README.md
```

### Step 2 — Connect Render

1. Visit the [Render Dashboard](https://dashboard.render.com/).
2. Select New.
3. Choose Static Site.
4. Connect the GitHub repository.
5. Configure the deployment settings.

### Render Configuration

| Configuration | Value |
|---|---|
| Service Type | Static Site |
| Name | xs10-fieldnotes |
| Branch | main |
| Root Directory | Leave blank |
| Build Command | `mkdir -p dist && cp index.html dist/index.html` |
| Publish Directory | `dist` |
| Environment Variables | None |
| Auto Deploy | Enabled |

### Build Command

```bash
mkdir -p dist && cp index.html dist/index.html
```

### Publish Directory

```text
dist
```

### Step 3 — Deploy

Select Deploy Static Site and wait for the deployment process to complete.

Render will provide a public HTTPS address after successful deployment.

### Step 4 — Mobile Access

After deployment:

1. Open the website on your smartphone.
2. Allow location access if desired.
3. Verify the weather information.
4. Open the browser menu.
5. Select Add to Home Screen if available.

The website can then be accessed quickly during photography sessions.

---

## 🔒 Privacy

Fieldnotes follows a lightweight client-side approach to data management.

The application does not require:

- User registration
- Email authentication
- Passwords
- Personal accounts
- A dedicated user database

### Location Information

Device location is requested through the browser with user permission.

Coordinates are rounded to two decimal places before being sent to Open-Meteo for weather retrieval.

Manual city searches are also submitted to the weather provider's geocoding service.

### Local Storage

The application stores selected preferences locally, including:

- Selected focal length
- Preferred city
- Location preference

The current GPS coordinates remain in the open page's memory.

Users can reset their saved weather preferences through the location settings.

---

## ✅ Testing

The application has undergone functional and responsive testing.

### Responsive Testing

| Screen Width | Result |
|---|---|
| 320px | Passed |
| 390px | Passed |
| 820px | Passed |
| 1366px | Passed |

### Functional Testing

| Component | Result |
|---|---|
| Time-Based Photography Cards | Passed |
| Camera Settings Display | Passed |
| Aperture Selection | Passed |
| Lens Selection | Passed |
| Photography Preset Logic | Passed |
| Astrophotography Calculations | Passed |
| Weather API Data Retrieval | Passed |
| Simulated GPS Interaction | Passed |
| City Search Interaction | Passed |
| Local Storage | Passed |
| Weather Failure Handling | Passed |
| Mobile Layout | Passed |

Browser testing included simulated location and weather responses for repeatable interaction tests.

The production deployment should also be tested on physical mobile devices under real network and lighting conditions.

---

## ⚠️ Known Limitations

- The application cannot directly control camera hardware.
- The application cannot measure the exact light reaching a subject.
- Photography settings require adjustment according to actual shooting conditions.
- Weather information depends on external API availability.
- GPS functionality requires browser permission and a secure context.
- Time-based photography recommendations are approximate.
- Astrophotography calculations provide estimated exposure limits.
- A downloaded HTML copy supports offline photography references.
- Full Progressive Web App offline caching has not yet been implemented.

---

## 🔮 Future Improvements

The following features are planned for possible future versions.

- [ ] Progressive Web App support
- [ ] Installable mobile application
- [ ] Dark mode
- [ ] Complete Bangla and English language switching
- [ ] Weather-based camera setting suggestions
- [ ] Advanced golden hour calculator
- [ ] Blue hour calculator
- [ ] Moon phase tracking
- [ ] Milky Way visibility information
- [ ] Light pollution information
- [ ] Depth of field calculator
- [ ] Hyperfocal distance calculator
- [ ] Exposure triangle simulator
- [ ] ND filter exposure calculator
- [ ] Custom photography preset saving
- [ ] Photography session history
- [ ] EXIF metadata viewer
- [ ] Fujifilm film simulation recipes
- [ ] Photography composition tutorials
- [ ] Additional camera body support
- [ ] Multiple lens profiles
- [ ] Advanced offline functionality

---

## 📋 Version History

### Version 2.0

- Added 12 interactive photography setting cards.
- Added weather API integration.
- Added GPS-based location support.
- Added manual city search.
- Added sunrise and sunset information.
- Added local time indicators.
- Added weather preference storage.
- Added manual exposure recommendations.
- Improved mobile responsiveness.
- Improved access to subject-based settings.

### Version 1.0

- Initial photography dashboard.
- Fujifilm X-S10 camera guide.
- Subject-based photography presets.
- Custom Auto ISO recommendations.
- Astrophotography calculator.
- Moon photography settings.
- Interactive lighting illustrations.
- Bangla photography tips.
- Camera troubleshooting guide.

---

## 📚 References

The application was developed using manufacturer documentation, photography educational resources and technical API documentation.

### Fujifilm Official Documentation

- [Fujifilm X-S10 Owner's Manual](https://app.fujifilm-dsc.com/en/manual/x-s10/)
- [Camera Specifications](https://app.fujifilm-dsc.com/en/manual/x-s10/technical_notes/spec/)
- [ISO and Sensitivity](https://app.fujifilm-dsc.com/en/manual/x-s10/taking_photo/iso/)
- [Shooting Modes](https://app.fujifilm-dsc.com/en/manual/x-s10/taking_photo/shooting_mode/)
- [Autofocus Settings](https://app.fujifilm-dsc.com/en/manual/x-s10/menu_shooting/af_mf_setting/)
- [Manual Focus](https://app.fujifilm-dsc.com/en/manual/x-s10/taking_photo/manual-focus/)
- [Image Quality Settings](https://app.fujifilm-dsc.com/en/manual/x-s10/menu_shooting/image_quality_setting/)
- [Shooting Settings](https://app.fujifilm-dsc.com/en/manual/x-s10/menu_shooting/shooting_setting/)

### Lens Documentation

- [Viltrox Official Website](https://viltrox.com/)
- [Viltrox Lens and Firmware Index](https://viltrox.com/pages/sitemap)

### Photography Educational Resources

- [PhotoPills](https://www.photopills.com/)
- [Milky Way Photography Guide](https://www.photopills.com/articles/milky-way-photography-guide)
- [NPF Rule and Milky Way Photography](https://www.ssccphotography.org/wp-content/uploads/2026/04/Milky-Way-Photography.pdf)
- [Nikon Lunar Photography Guide](https://www.nikonusa.com/learn-and-explore/c/tips-and-techniques/capturing-and-compositing-lunar-solar-eclipses)

### Development Resources

- [Open-Meteo API](https://open-meteo.com/)
- [Open-Meteo Documentation](https://open-meteo.com/en/docs)
- [Open-Meteo Terms of Use](https://open-meteo.com/en/terms)
- [MDN Web Documentation](https://developer.mozilla.org/)
- [GitHub Documentation](https://docs.github.com/)
- [Render Static Site Documentation](https://render.com/docs/static-sites)

---

## ⚖️ Disclaimer

Fieldnotes is an independent personal photography project developed for educational and practical photography purposes.

This project is not officially affiliated with, endorsed by or sponsored by Fujifilm Corporation or Viltrox.

All trademarks, brand names and product names belong to their respective owners.

Camera specifications and control descriptions are based on published documentation.

Photography presets represent practical starting recommendations based on photography principles and personal preferences.

Weather data is provided by Open-Meteo, with location search data sourced through GeoNames.

---

## 👨‍💻 Author

### Fahim Abrar

**Photography Enthusiast | Web Development Enthusiast**

Developed as a personal photography companion to simplify camera settings, improve photography knowledge and make photography more accessible during real-world shooting sessions.

---

<div align="center">

### 📸 Fieldnotes

**Every photograph begins with a moment.**

**Learn the settings. Understand the light. Capture the story.**

Built with passion for photography.

⭐ If you find this project useful, consider giving it a star on GitHub.

</div>





