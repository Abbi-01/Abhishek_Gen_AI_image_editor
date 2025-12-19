# GenEdit — AI Image Editor (MVP)

**Created by: Abhishek Singh**

GenEdit is a smart image editing app that lets you edit pictures using simple text commands. Just tell the app what you want to do, and AI will do it for you. You can upload images, search for them using descriptions, and keep track of all your edits.

## 🚀 What It Does

### Main Features
- **AI Image Editing**: Edit your images by typing what you want (powered by Google Gemini)
- **Auto Captions**: The app writes captions for your images automatically
- **Smart Search**: Find images by describing them in plain English (powered by OpenAI)
- **Edit History**: See all changes made to an image and undo them if needed
- **Image Library**: Keep all your images organized in one place

### What You Can Do
- **Edit with Text**: Type things like "Remove background", "Add tree in background", "Make more vibrant"
- **Search Easily**: Search for images by typing "beach photos", "product images", "person with dog"
- **Quick Edits**: Use ready-made buttons for common editing tasks
- **Track Changes**: See every edit you made and go back to any old version
- **Auto Tags**: The app tags your images automatically

## 🛠️ What's Used to Build This

- **Web Interface**: Streamlit
- **Image Handling**: PIL (Python Imaging Library)
- **AI Tools**: 
  - Google Gemini 2.5 Flash (for editing images and writing captions)
  - OpenAI text-embedding-3-small (for search)
- **Data Storage**: JSON files and local folders
- **Search System**: Vector similarity search using numpy

## 📋 What You Need Before Starting

- Python 3.8 or newer
- Google AI Studio API key (for Gemini)
- OpenAI API key (for search)

## 🔧 How to Set It Up

1. **Download the code**:
   ```bash
   git clone <repository-url>
   ```

2. **Install required packages**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Add your API keys**:
   Create a file called `.env` in the main folder:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   GEN_API_KEY=your_gemini_api_key_here
   OPENAI_API_KEY=your_openai_api_key_here
   ```

4. **Start the app**:
   ```bash
   streamlit run streamlit_app.py
   ```

## 🖥️ How to Use It

### Upload Images
1. Go to the "Add Image" page
2. Choose an image file (PNG, JPG, JPEG)
3. Add a title if you want
4. The app automatically creates captions and makes the image searchable

### Search for Images
1. Open the "Library" page
2. Type what you're looking for (like "sunset photos" or "people smiling")
3. Look through the results or see all your images

### Edit Images
1. Click on any image in your library
2. Go to the Image Detail (by ID) page to see the image you selected. (Important step)
3. Use quick edit buttons:
   - Remove background
   - Add tree in background  
   - Make vibrant
4. Or type your own editing instructions
5. Check the edit history and restore old versions if needed

### Working with Versions
- Every edit saves a new version and keeps the original safe
- See all versions from the image detail page
- Go back to any old version with one click
- Each version shows what edit was made

## 📁 How Files Are Organized

```
GenEdit-AI-Image-Editor/
├── streamlit_app.py      # Main app file
├── storage.py            # Saves and loads data
├── ai_utils.py          # Connects to AI tools (Gemini, OpenAI)
├── requirements.txt     # List of needed packages
├── README.md           # This file
├── .env                # Your API keys (you need to create this)
└── data/               # Where images are saved
    ├── metadata.json   # Image info and search data
    └── [image-folders] # Folders for each image's versions
```

## 🔑 Getting API Keys

### Google AI Studio (Gemini)
1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Create an API key
3. Put it in your `.env` file as `GEMINI_API_KEY` and `GEN_API_KEY`

### OpenAI
1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Create an API key
3. Put it in your `.env` file as `OPENAI_API_KEY`

## 🎯 What You Can Use This For

- **Social Media**: Quickly edit images for posts, blogs, or ads
- **Photo Collections**: Organize and search through lots of photos
- **Design Work**: Try different edits and keep track of what you tried
- **Consistent Edits**: Use the same edit on multiple images
- **Personal Photos**: Organize and find your personal pictures easily

## 🚧 What It Can't Do (Yet)

- Works for one person only (no sharing with others)
- Saves files on your computer only (not in the cloud)
- Only works with PNG, JPG, and JPEG images
- Needs internet to work (for AI features)
- Limited by how much you can use the AI APIs

## 🔮 What's Coming Next

- [ ] Let multiple people use it
- [ ] Save to the cloud (AWS S3, Google Cloud)
- [ ] Edit many images at once
- [ ] Better search filters and sorting
- [ ] Export and import features
- [ ] Works better on phones
- [ ] Use more AI tools
- [ ] Let people work together in real-time

## 🤝 Want to Help Improve This?

1. Fork the code repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Save your changes (`git commit -m 'Add amazing feature'`)
4. Upload your branch (`git push origin feature/amazing-feature`)
5. Create a Pull Request

## 📝 License

This project uses the MIT License - check the LICENSE file for more info.

## 🆘 Need Help?

If something isn't working:

1. Check the console for error messages
2. Make sure all API keys are correct in the `.env` file
3. Make sure all packages are installed
4. Make sure the `data/` folder can read and write files

## 🙏 Thanks To

- Google Gemini for the image editing AI
- OpenAI for the search technology
- Streamlit for making the web interface easy to build
- All the open-source tools we used

---

**GenEdit MVP** - Edit images with AI using simple text commands.

**Developer: Abhishek Singh**
