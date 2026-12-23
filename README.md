
import tkinter as tk
from tkinter import messagebox
import requests

API_KEY =" a1f6f120af6f9428d6d8f47e09d5c527"

def get_weather():
    city = city_entry.get().strip()

    if not city:
        messagebox.showwarning("Warning", "Enter city name")
        return

    url = (
        "https://api.openweathermap.org/data/2.5/weather"
        f"?q={city}&appid={API_KEY}&units=metric"
    )

    try:
        response = requests.get(url, timeout=10)
        data = response.json()

        if response.status_code != 200:
            messagebox.showerror("Error", "City not found")
            return

        temperature = data["main"]["temp"]
        humidity = data["main"]["humidity"]
        condition = data["weather"][0]["description"]

        result_label.config(
            text=f"City: {city.title()}\n"
                 f"Temperature: {temperature} °C\n"
                 f"Humidity: {humidity}%\n"
                 f"Weather: {condition}"
        )

    except requests.RequestException:
        messagebox.showerror("Error", "Network connection problem")

root = tk.Tk()
root.title("Weather App")
root.geometry("400x350")
root.configure(bg="lightblue")

heading = tk.Label(
    root, text="WEATHER APP",
    font=("Arial", 20, "bold"),
    bg="lightblue"
)
heading.pack(pady=20)

city_entry = tk.Entry(root, font=("Arial", 14))
city_entry.pack(pady=10)

search_button = tk.Button(
    root, text="Get Weather",
    command=get_weather
)
search_button.pack(pady=10)

result_label = tk.Label(
    root, text="Enter a city to check weather",
    font=("Arial", 12),
    bg="lightblue"
)
result_label.pack(pady=20)

root.mainloop()
# Weather-app-with-open-API-KEY