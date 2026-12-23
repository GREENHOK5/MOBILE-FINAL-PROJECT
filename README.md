# MOBILE-FINAL-PROJECT

OSAMA HAYDER MOHAMMED

The main idea of this project is a simple, cloudconnected Flutter Book Store and Personal Watchlist app that combines a public REST API
with a Cloud Firebase Firestore every user can discover books and keep their own private reading list synced online

Features:
Book Search (Open Library API):
 Browse books with titles, authors, and cover thumbnails; filter loaded results live as you type (onChanged) or press Enter to query Open Library for new titles (onSubmitted)

Dedicated Book Details Page:
 Tapping any book navigates to BookDetailsScreen, which shows the cover, author, and description fetched on demand from Open Library's Works API

Cloud-Synced Watchlist (Cloud Firestore): 
Pressing Save Book stores the book as a JSON-like document at users/{userId}/watchlist/{bookId}, and StreamBuilder updates the Watchlist screen in real time whenever data changes

Automatic User Isolation (Firebase Auth):
 Anonymous sign-in gives each user/device a unique uid with no login form required, and Firestore security rules ensure users only read or modify their own watchlist
