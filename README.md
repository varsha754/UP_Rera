gitg# UP RERA Project Scraper

A Python-based web scraper for collecting real estate project information from the Uttar Pradesh Real Estate Regulatory Authority (UP RERA) website.

## Overview

This project automates the extraction of detailed information about real estate projects registered with UP RERA, including project details, promoter information, and regulatory compliance data.

## Features

- **Automated Web Scraping**: Uses Selenium WebDriver to automate navigation and data extraction from the UP RERA website
- **District-based Search**: Supports searching projects by district (e.g., Gautam Buddha Nagar, Ghaziabad)
- **Multi-window Handling**: Manages multiple browser windows/tabs for detailed project information
- **Data Extraction**: Collects comprehensive project data including:
  - Project Basic Information
  - Promoter Details
  - RERA Registration Numbers
  - Project Status and Dates
  - Location Information
- **PDF Parsing**: Includes PyPDF2 integration for extracting information from PDF documents
- **OCR Capabilities**: Uses Tesseract for optical character recognition of images

## Dependencies

```
pandas
selenium
pillow (PIL)
opencv-python (cv2)
beautifulsoup4
pytesseract
PyPDF2
requests
```

## Installation

1. Install Python dependencies:
   ```bash
   pip install pandas selenium pillow opencv-python beautifulsoup4 pytesseract PyPDF2 requests
   ```

2. Install ChromeDriver:
   - Download from [ChromeDriver Downloads](https://chromedriver.chromium.org/)
   - Ensure it's in your PATH or specify the path in the code

3. Install Tesseract OCR (if using OCR features):
   - Download from [Tesseract GitHub](https://github.com/UB-Mannheim/tesseract/wiki)

## Usage

### Running the Notebook

1. Open `UP_RERA.ipynb` in Jupyter Notebook or VS Code
2. The notebook guides you through:
   - Initializing the Chrome WebDriver
   - Navigating to the UP RERA website
   - Searching for projects by district
   - Extracting project information
   - Handling multiple windows for detailed data

### Key Steps in the Workflow

1. **Initialize Browser**: Creates a fresh Chrome profile to avoid conflicts
2. **Navigate to Website**: Goes to https://www.up-rera.in/
3. **Select Registered Projects**: Locates and clicks on the "Registered Projects" section
4. **Search by District**: Uses the search box to filter projects by district
5. **Extract Project Data**: Scrapes summary data from the projects table
6. **Collect Details**: Opens each project link and extracts detailed information
7. **Parse Information**: Extracts project basic info, promoter details, and other relevant data

## Code Structure

The notebook is organized into several sections:

1. **Imports & Setup**: All required libraries and configurations
2. **Browser Initialization**: `method1_fresh_profile()` - Creates a Chrome WebDriver instance
3. **Navigation**: Code to load the website and locate important sections
4. **Data Scraping**: Multiple cells handling different aspects of data collection
5. **Data Processing**: Parsing and organizing scraped information
6. **Output**: Final data storage and export

## Features in Detail

### Web Driver Configuration
- Uses Chrome with custom user data directory
- Includes anti-automation detection measures
- Supports window maximization and smooth scrolling

### Data Extraction Methods
- XPath-based element selection
- Handling of dynamic content and pagination
- JavaScript execution for scrolling and element interaction
- Stale element reference handling

### Error Handling
- TimeoutException handling for element presence
- NoSuchElementException for missing elements
- StaleElementReferenceException management
- WebDriverException handling

## Important Notes

- **Manual Intervention**: The notebook includes a step where you need to manually click "Registered Projects" before proceeding
- **Dynamic Content**: The website uses dynamic loading; waits are implemented to ensure content loads
- **Rate Limiting**: Sleep timers are included between requests to avoid overwhelming the server
- **Window Management**: The scraper manages multiple browser windows for handling detail pages

## Output Data

The scraper collects the following information per project:

- **Summary Data**: Sr No, Promoter, Project Name, RERA Number, Type, District, Dates
- **Detailed Data**: Project basic information extracted from detail pages
- **Links**: Relevant project documentation and registration links

## Troubleshooting

1. **ChromeDriver Version Mismatch**: Ensure ChromeDriver version matches your Chrome browser
2. **Element Not Found**: Increase wait times or check if the website structure has changed
3. **Stale Element Reference**: Already handled in the code with element relocation
4. **Automation Detection**: The code includes measures to avoid detection; use fresh profiles

## Future Enhancements

- Database integration for storing scraped data
- Scheduling for periodic updates
- Data validation and cleaning
- Export to multiple formats (CSV, JSON, Excel)
- Advanced filtering and search capabilities

## Legal Notice

This scraper is for educational purposes. Ensure compliance with the website's terms of service and robots.txt before using for production purposes. Always respect rate limits and server resources.

## Author

Created for UP RERA project data collection and analysis.

## License

This project is provided as-is for educational purposes.
