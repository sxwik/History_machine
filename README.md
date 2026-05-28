# Wikipedia Archive Explorer

A web-based interface for exploring the deep archives of Wikipedia. This application allows users to discover historical events through dates, search terms, and even features a "cursed random" mode for digging up obscure trivia.

## Features

- **Date-Based Exploration**: Enter a month and day (with an optional year restriction) to fetch significant historical events that happened on that date.
- **Advanced Contextual Search**: Search for specific terms across Wikipedia to fetch relevant article snippets and full content.
- **Cursed Random Mode**: Feeling lucky? The "Explore Random" generator will often pick a random date, but sometimes (30% chance) it dives into the darkest corners of Wikipedia, returning articles on obscure disasters, ancient kings, weird accidents, extinct species, and unsolved mysteries.
- **Dynamic Article View**: Displays standard Wikipedia metadata, an event abstract, and related page images.
- **Text Highlighting**: Use the in-page highlight tool to quickly locate specific terms within a lengthy Wikipedia article.
- **Recent Views Sidebar**: Keeps track of your reading history so you can jump back to previous articles.
- **"See Also" Suggestions**: Extends articles with related topics fetched dynamically from the Wikipedia REST API.

## Technical Details

- **Frontend Architecture**: Built using highly optimized vanilla HTML, CSS, and JavaScript. No external build frameworks or heavy libraries are required to run the foundational UI.
- **API Integration**: Connects to multiple Wikipedia API endpoints:
  - `action=query&list=search`: For phrase and query-based searches.
  - `action=query&prop=extracts|categories|pageimages`: To pull the detailed contents, images, and category tags of specific pages.
  - `REST API (/page/related/)`: To fetch the "See Also" recommendations.
- **Styling**: Mimics the classic clean Wikipedia interface utilizing robust custom CSS properties.

## How to Run

1. Simply open the `index.html` file in your preferred modern web browser.
2. The application is completely client-side and interacts directly with open Wikipedia APIs—no authentication or backend required.

## Usage Guide

1. **Search Portal**: 
   - Choose a Month and Day, then click **Search Archives**.
   - Use the **Advanced Context Search** box to search directly by keywords.
2. **Explore Random**: Click this to jump down the rabbit hole.
3. **Article Tools**: While viewing an article:
   - Use the **Highlight on page** field at the top of the article to colorize specific words.
   - Click **Read Next Event** to see another article related to your initial search query.
   - Copy a clean text version to your clipboard using the **Copy to Clipboard** button.
   - Download the current article as a text file to your device using the **Download .txt** button.
