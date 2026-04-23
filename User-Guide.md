# 📱 Note App – User Guide

## 📌 Overview

This application is a Progressive Web App built using Ionic and Angular standalone components. It allows users to create, manage, and search notes with persistent local storage and initial data loaded from an external API.

---

## 🧭 Features

### 📝 Create Note

* Navigate to “Add Note”
* Enter title and content
* Click **Save**

---

### 📖 View Notes

* Notes are displayed on the Home page
* Click any note to view details

---

### ✏️ Edit Note

* Open a note
* Modify title or content
* Click **Save Changes**

---

### 🗑️ Delete Note

* Open a note
* Click **Delete**
* Confirmation is shown via toast/alert

---

### 🔍 Search Notes

* Use the search bar on the Home page
* Notes filter dynamically based on input

---

## 💾 Data Storage

* Notes are stored locally using Ionic Storage
* Data persists even after refreshing the app

---

## 🌐 External API

* Initial notes are loaded from an external API:
  https://jsonplaceholder.typicode.com/posts
* Data is fetched using Angular HttpClient and Observables
* API data is stored locally after first load

---

## 📱 Capacitor Plugin

* The app uses the Capacitor Toast plugin
* Displays feedback when notes are added, updated, or deleted
* Uses browser fallback (alert) when running in web mode

---

## 🧠 Architecture

The application is structured as follows:

* **Pages**: UI components (Home, Add Note, Note Detail)
* **Services**:

  * NotesService → handles CRUD and storage
  * ApiService → handles HTTP requests
* **Models**:

  * Note interface defines data structure

---

## 📌 Technologies Used

* Angular (Standalone Components)
* Ionic Framework
* Capacitor
* Ionic Storage
* Angular HttpClient (Observables)