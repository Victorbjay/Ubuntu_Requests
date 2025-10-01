# 🌍 Ubuntu Image Fetcher  

A mindful Python tool to connect with the global community of the internet, fetch shared images, and organize them respectfully.  

Inspired by the **Ubuntu philosophy**:  
> "A person is a person through other persons."  

This program emphasizes **community, respect, and sharing** while learning Python libraries and file handling.  

---

## ✨ Features
- ✅ Fetches images from given URLs  
- ✅ Saves them into a `Fetched_Images` folder  
- ✅ Creates the folder automatically if it doesn’t exist  
- ✅ Extracts filename from URL (fallback if missing)  
- ✅ Prevents duplicate downloads using file hashing  
- ✅ Handles **multiple URLs at once**  
- ✅ Gracefully handles HTTP and connection errors  

---

## 📂 Example Run
```bash
$ python ubuntu_fetcher.py
🌍 Welcome to the Ubuntu Image Fetcher
A tool for mindfully collecting images from the web

Please enter image URLs (separated by spaces): https://example.com/wallpaper1.jpg https://example.com/wallpaper2.png

✓ Successfully fetched: wallpaper1_a3f2b9c1.jpg
✓ Image saved to Fetched_Images/wallpaper1_a3f2b9c1.jpg
✓ Successfully fetched: wallpaper2_c8e93d5a.png
✓ Image saved to Fetched_Images/wallpaper2_c8e93d5a.png

Connection strengthened. Community enriched. ✨
```
