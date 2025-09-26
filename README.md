# Country + Weather Search

# Project Description
This is a very simple project that lets you type in a country name and see its capital, population, and current temperature. I built this as a practice exercise to learn how to use two different APIs, join their data together, and display them in a table. I also added a search bar so you can pick any country, and if the name is typed wrong, it will show a clear error message.

# APIs Used
- REST Countries API – [https://restcountries.com/](https://restcountries.com/)  
  Used to get country details such as capital, population, and coordinates.  
- Open-Meteo API – [https://open-meteo.com/](https://open-meteo.com/)  
  Used to get the current weather based on the country's latitude and longitude.

# How to Set Up and Run Locally
1. Download or copy the `index.html` file.
2. Open it in VS Code (or any code editor).
3. Right-click the file and select "Open with Live Server" (or just open it in your browser by double-clicking).
4. Type a country name in the search bar and press Fetch Data.

# How the Data Join Works
The project first fetches information about the country from the REST Countries API.  
From that data, it extracts the latitude and longitude and sends them to the Open-Meteo API to get the current temperature.  
Both results are combined into a single row in the table.  

Example:  
If you type `Japan`, REST Countries gives the capital `Tokyo` and its coordinates.  
Those coordinates are then used in Open-Meteo to get the temperature in Tokyo, which is shown along with the country’s name and population.

# Known Limitations
- The weather data only shows the current temperature, not forecasts.
- If a country has no capital city in the API data, the project will show an error.
- You must spell the country name correctly for it to work.

# AI Usage Note
I made most of the code myself and based it off of my earlier project.  
However, I asked AI to help me design the front-end better and add the search bar feature so the user can type a country name.  
AI also helped me write this README in a more organized and clear format.
