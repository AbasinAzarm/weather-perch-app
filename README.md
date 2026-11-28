# Artistic Weather Experience

**DTC 477 — Final Project**  
**Abasin Azarm**

## Project overview

For my DTC 477 final project, I created an interactive artistic weather application driven by real weather data. The central character is a bird sitting on a branch. As the weather changes, the bird and its environment respond through movement, different artwork, and animated effects.

I wanted the application to be artistic but also useful. The animated scene is the main focus, while users can still search for a city and read its weather conditions and forecast.

**Live website:** https://dtc-wsuv.org/aazarm25/weather-perch-app/  
**GitHub repository:** https://github.com/AbasinAzarm/weather-perch-app


## How to use the application

1. Open the website. It starts with a neutral scene until a city is selected.
2. Search for a city and select the correct location from the results.
3. Choose **Today** for current conditions or **Tomorrow** for the forecast. The hourly timeline shows the remaining hours of Today or all 24 hours of Tomorrow.
4. Switch between **°F** and **°C** if needed. Wind speeds are shown in mph.
5. Search for another city at any time. Significant-weather notices appear below the timeline only when the forecast meets the application's notice thresholds.

## Weather artwork and behavior

The application uses seven main visual weather categories: **clear/sunny, partly cloudy, overcast, rainy, snowy, stormy, and foggy**. The bird and branch are one image, with different versions for weather conditions. The scene is designed to keep their placement consistent as the artwork changes.

- **Wind:** The bird and branch sway around a fixed point. Higher wind speeds produce stronger movement. In rainy conditions, the bird artwork changes when wind reaches **25 mph**.
- **Rain:** Canvas raindrops respond to measured rainfall and wind. Wind tilts and pushes them to the right, with a maximum artistic tilt of approximately 30°. A rainy background can appear without falling raindrops when current rain and showers are measured as zero.
- **Snow:** Snowflakes fall at varying speeds, move gently from side to side, and drift farther to the right as wind increases.
- **Clouds:** Partly cloudy scenes use a moving cloud layer that repeats across the sky. Wind changes the cloud speed.
- **Fog:** Two mist layers move at different speeds, creating shifting areas of denser and lighter fog.
- **Lightning:** Stormy scenes can display brief branching lightning flashes.

For **Tomorrow**, the main background is selected using the weather category that appears most often in the hourly forecast. The weather display and animations use the corresponding forecast measurements.

The app also groups consecutive hours of significant conditions into readable notices. The application-defined triggers are heavy rain (at least 7.5 mm/hour), heavy snow (at least 2 cm/hour), strong wind (at least 35 mph), and thunderstorm weather codes 95, 96, or 99. These are **not official emergency warnings**. If no qualifying conditions are forecast, the notices section stays hidden; the app does not invent warnings for demonstration.

## From two Front-End Modules to the final project

I used my two Front-End Module assignments as separate experiments before combining their working parts into the final application.

### Front-End Module #1 — API and Canvas rain

My first experiment, **Rain Study: Weather as Motion**, connected JavaScript's `fetch()` function to Open-Meteo's current weather data for Seattle. It displayed weather measurements and used an array of raindrops on an HTML Canvas. I tested different rain intensities and wind speeds, including how raindrops should tilt, drift, and continue covering the scene in stronger wind. The test controls changed only the animation, not the real API readings.

This experiment helped me understand how weather data could become visual movement, and how arrays and `requestAnimationFrame()` work together to animate many objects.

### Front-End Module #2 — Wind and bird movement

My second experiment focused on the bird and branch. JavaScript used `Math.sin()` to create back-and-forth movement, and Canvas transformations (`translate()` and `rotate()`) to rotate the bird-and-branch image around a fixed point. Live wind readings and temporary test settings allowed me to compare how the movement should change with wind speed. I also tested image switching and corrected the branch's position and rotation pivot.

This experiment helped me understand movement over time, frequency, amplitude, rotation, and why the pivot point matters. The two experiments were developed and tested independently before their JavaScript techniques were combined in one Canvas animation loop.

## JavaScript and project structure

The main technical parts of the final application are:

- **Open-Meteo API:** geocoding to find locations and forecast requests to retrieve current and hourly weather, using `fetch()` and JSON data.
- **Canvas 2D and `requestAnimationFrame()`:** one animation loop for the bird, precipitation, clouds, fog, and lightning.
- **JavaScript arrays, objects, functions, and conditionals:** weather-category selection, hourly forecasts, particle systems, wind thresholds, and notices.
- **DOM events and updates:** city search, Today/Tomorrow selection, temperature conversion, and the horizontally scrolling hourly timeline.
- **Error handling:** invalid searches, retrying a failed weather request once, and preventing older searches from replacing newer results.

The published website is a static HTML/CSS/JavaScript project and does not require a build system or package installation.

```text
index.html          Main page, styles, and JavaScript
images/             16 optimized WebP images used by the website
README.md           Project overview and documentation
```

The original PNG artwork is kept separately as a development backup. The website loads the smaller WebP files so the images transfer more efficiently.

## Running the project

Open `index.html` using a local development server such as the **Live Server** extension in VS Code, or visit the published GitHub Pages URL. An internet connection is required to retrieve live weather data from Open-Meteo. Keep the `images` folder next to `index.html` and preserve the existing asset filenames.

## Development, testing, and limitations

I developed the application in stages, testing each new feature before proceeding. Tests included city searches for Paris and Tokyo; the Today/Tomorrow timeline; temperature conversion; different wind and precipitation conditions; cloud, fog, and lightning movement; bird-image selection; and interface changes. Temporary simulation controls were useful during development, but they were removed from the final version so visitors see real weather data only.

The interface was reviewed at desktop and mobile widths. The hourly timeline can be scrolled horizontally, including with the keyboard. The actual published GitHub Pages site still needs to be checked after deployment.

Weather availability depends on Open-Meteo and the user's internet connection. Not every animated condition can be observed on demand using live weather. The art direction is illustrative: for example, the animated rain, snow, clouds, and fog move left to right in response to wind speed rather than following the API's compass wind direction.

## AI assistance and my contribution

I used **ChatGPT with JS Mentor Pro** throughout development. AI helped organize the JavaScript logic, generate and explain code for API requests and Canvas animations, troubleshoot problems, revise the interface, optimize images, and prepare documentation. The application was not written entirely by me without assistance.

The collaboration was also part of how I learned JavaScript. For each stage, ChatGPT explained what the new code did, how it worked, and why it was needed, then asked understanding questions related to the code. I reviewed those explanations, answered the questions, ran the application in my browser, reported problems, and decided how the features should behave. I developed the original concept, directed the artwork and design decisions, selected animation rules, evaluated the results, and requested changes when something did not work or look right.

The two Front-End Modules followed the same approach: AI helped with implementation and explanations, while I tested the experiments, assessed their behavior, and made decisions about revisions. The final project combined what I had tested and learned in those modules.

**Development conversation / AI-use record:**   https://chatgpt.com/share/6b0b564f-e1d8-83e8-aa11-51ee8dff96d5

## Sources and asset credits

- **Weather data and geocoding:** [Open-Meteo](https://open-meteo.com/) — [API documentation](https://open-meteo.com/en/docs).
- **Artwork:** Weather backgrounds and bird/branch variations were generated and revised using AI image-generation tools under my creative direction. I selected, edited, and refined the artwork for this project. The final website uses optimized WebP copies of those assets.
- **Code and writing assistance:** ChatGPT / JS Mentor Pro, as described above. The development conversation or export should be included with the class's AI-use disclosure.

---

*Prepared for the DTC 477 final project. 