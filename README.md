# weathe
import requests

def get_weather(city, api_key="your_api_key_here"):
    base_url = "http://api.openweathermap.org/data/2.5/weather"
    
    params = {
        'q': city,
        'appid': api_key,
        'units': 'metric',
        'lang': 'ru'
    }
    
    try:
        response = requests.get(base_url, params=params)
        data = response.json()
        
        if response.status_code == 200:
            return {
                'city': data['name'],
                'temp': data['main']['temp'],
                'feels_like': data['main']['feels_like'],
                'humidity': data['main']['humidity'],
                'description': data['weather'][0]['description'],
                'wind': data['wind']['speed']
            }
        else:
            return f"Ошибка: {data.get('message', 'Unknown error')}"
            
    except requests.exceptions.RequestException:
        return "Ошибка подключения к интернету"

def main():
    print("=== Погодное приложение ===")
    
    # Бесплатный API ключ можно получить на openweathermap.org
    api_key = input("Введите API ключ (или нажмите Enter для демо): ") or "demo"
    
    if api_key == "demo":
        print("\nДемо-режим: Москва")
        weather = {
            'city': 'Москва',
            'temp': 15,
            'feels_like': 14,
            'humidity': 65,
            'description': 'облачно',
            'wind': 3.2
        }
    else:
        city = input("Введите город: ")
        weather = get_weather(city, api_key)
    
    if isinstance(weather, dict):
        print(f"\nПогода в {weather['city']}:")
        print(f"Температура: {weather['temp']}°C")
        print(f"Ощущается как: {weather['feels_like']}°C")
        print(f"Влажность: {weather['humidity']}%")
        print(f"Описание: {weather['description']}")
        print(f"Ветер: {weather['wind']} м/с")
    else:
        print(weather)

if __name__ == "__main__":
    main()
