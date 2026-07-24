# ☕ Coffee & WiFi Finder

A Flask web application that helps users discover cafes suitable for studying, working remotely, or relaxing. Users can browse a collection of cafes and contribute new ones by submitting details such as location, opening hours, coffee quality, WiFi strength, and power outlet availability.

---

## ✨ Features

- 📋 View all cafes in a clean table
- ➕ Add new cafes through a validated form
- 📍 Open cafe locations directly in Google Maps
- ☕ Rate coffee quality
- 📶 Rate WiFi strength
- 🔌 Rate power outlet availability
- ⏰ Store opening and closing times
- 📱 Responsive interface built with Bootstrap

---

## 🛠️ Tech Stack

- Python
- Flask
- Flask-WTF
- WTForms
- Bootstrap 5
- Jinja2
- HTML5
- CSS3
- CSV (Data Storage)

---

## 📂 Project Structure

```
Coffee-Wifi/
│
├── static/
│   └── css/
│       └── styles.css
│
├── templates/
│   ├── add.html
│   ├── base.html
│   ├── cafes.html
│   └── index.html
│
├── cafe-data.csv
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/your-username/coffee-wifi-finder.git
```

### Move into the project

```bash
cd coffee-wifi-finder
```

### Create a virtual environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the application

```bash
python main.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

## 📸 Screenshots

### Home Page

![Home](screenshots/homepage.png)
![Data](screenshots/data.png)
![Form](screenshots/form.png)
---

## 🎯 Future Improvements

- 🗄️ Replace CSV with SQLite/PostgreSQL
- 🔍 Search cafes by name or city
- ⭐ Sort and filter cafes by ratings
- ✏️ Edit existing cafe information
- 🗑️ Delete cafes
- 👤 User authentication
- ❤️ Favorite cafes
- 🖼️ Upload cafe images
- 📱 REST API support

---

## 📚 What I Learned

This project helped me practice:

- Flask routing
- Jinja templating
- Flask-WTF forms
- WTForms validation
- Reading and writing CSV files
- Bootstrap integration
- Template inheritance
- Building responsive web pages

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Pranav Kumar**

Backend Developer | Python | Flask | FastAPI | SQL | DSA

If you found this project helpful, consider giving it a ⭐ on GitHub!