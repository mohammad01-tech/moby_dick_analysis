# 📘 Word Frequency & Thematic Analysis of *Moby Dick* using NLP

## 📖 Project Overview  
This project explores **Herman Melville’s classic novel _Moby Dick_** using **Natural Language Processing (NLP)** techniques. The objective is to analyze word frequency patterns, uncover dominant themes, and prepare for deeper chapter-wise and sentiment analysis.

This project demonstrates:
✔ Web scraping from Project Gutenberg  
✔ Text cleaning & preprocessing  
✔ NLP-based tokenization, stopword removal, normalization  
✔ Word frequency analysis  
✔ Word cloud visualization  
✔ Preparing for chapter-level thematic trends  

---

## 🎯 Key Goals

🔹 Extract readable text from the full novel  
🔹 Clean & prepare text for NLP analysis  
🔹 Identify the most frequently used words and themes  
🔹 Visualize word patterns using bar charts and word clouds  


---

## 🛠 Tools & Technologies

| Category | Tools/Libraries |
|----------|------------------|
| Web Scraping | requests, BeautifulSoup |
| Text Cleaning | re (Regex), string |
| NLP Processing | nltk (tokenization, stopwords) |
| Data Analysis | pandas, Counter |
| Visualization | matplotlib, seaborn, WordCloud |
| Others | collections, Python |

---

## 📦 Data Source

📘 **Source:** Project Gutenberg  
🔗 URL: *Moby Dick; or, The Whale*  
The HTML version of the book was extracted, cleaned, and prepared for analysis.

---

## 📊 Project Workflow

### 🧩 1. Data Extraction (Web Scraping)
- Scraped text from Project Gutenberg using requests & BeautifulSoup.
- Removed HTML tags and collected raw book text.


---

### 🧹 2. Text Cleaning
We removed:
✔ Project Gutenberg license and metadata  
✔ Table of contents (CONTENTS, ETYMOLOGY, EXTRACTS)  
✔ HTML symbols, punctuation, special characters  
✔ Newline breaks, extra spaces  
✔ Extracted the real story beginning from **“Call me Ishmael.”**



---

### 🧠 3. NLP Processing
Applied NLP techniques to prepare meaningful textual data:
✔ Tokenization — split text into individual words  
✔ Normalization — converted text into lowercase  
✔ Stopword Removal — removed common words (the, is, and…)  
✔ Kept meaningful words — nouns, verbs, adjectives only  

📝 Final token count after cleaning: **~41,000 meaningful words**

---

### 📊 4. Word Frequency Analysis

We calculated how often each word appears in the entire novel.

![Top Words](images/top15.png)

📝 **Key Observations**
- The most frequent word in Moby Dick is “whale”, appearing nearly 1000+ times, showing its dominance as the central theme of the story.

- Other high-frequency words include “one”, “like”, “upon”, “ahab”, “ship”, “sea”, “man”, “captain”, all strongly related to the ocean, sailing, and characters.

- Character names like Ahab and words like ship, sea, boat, captain suggest that the novel heavily revolves around maritime life, whaling expeditions, and the obsession of Captain Ahab.

**Insight**: The frequent usage of oceanic, nautical, and character-based words shows that Melville emphasizes themes of obsession, sea voyages, human conflict, and nature’s dominance.

---

### ☁️ 5. Word Cloud Visualization

A visual representation of the most dominant words based on frequency.
 
`![Word Cloud](images/wordcloud.png)

- The largest words — whale, ship, sea, man, captain, ahab, time, one, boat — confirm that the story strongly revolves around sea journeys, whaling, and human fate.

- Words like “said”, “thought”, “seemed”, “must”, “way”, “life”, “world” reflect philosophical narration and introspective storytelling.

- Emotion-based and symbolic words like “death”, “life”, “soul”, “heart”, “strange”, “hand”, “water” highlight deeper themes of destiny, nature, survival, and humanity.

**Insight**: The word cloud shows an interesting mix of whaling terms, character names, and philosophical/emotional words, confirming that Moby Dick is not just about adventure — it's a symbolic and psychological exploration of human struggle and destiny.

### 6. Bigram Analysis – Most Frequent Word Pairs

![](images/bigrams.png)

- Frequent occurrence of whale-related bigrams (sperm whale, white whale, right whale) confirms that the novel is fundamentally centered around whaling, maritime life, and specifically the mythic whale Moby Dick.
- Character-centric bigrams such as captain ahab, cried ahab, and captain peleg highlight the importance of leadership, obsession, and key personalities in driving the narrative.
- Bigrams like aye aye and one hand reflect true nautical terminology, providing evidence of authentic sea-voyage storytelling.
- Pairings such as old man suggest philosophical depth, human condition, age, wisdom, and fate — all key themes explored by Melville.

**📌 Insight Summary:**

Unlike single-word frequency, bigram analysis reveals richer narrative context, highlighting key themes of obsession (Captain Ahab & Moby Dick), whaling and ship life, and philosophical depth of human existence.
---

## 🔎 Insights from Analysis

| Theme | Common Words Found |
|-------|---------------------|
| Ocean & Environment | sea, water, storm, boat, wind |
| Whaling & Hunting | whale, harpoon, crew, ship |
| Psychology & Obsession | ahab, fate, madness, captain |
| Adventure & Journey | voyage, sail, travel, men |

---

## ❓ Key Questions Answered

| Question | Insight |
|----------|---------|
| What are the most frequent words in the novel? | whale, captain, ship, ahab, sea |
| What do the word frequencies reveal about themes? | Adventure, danger, whaling, obsession |
| Which characters dominate the text? | Ahab, Ishmael, Queequeg |
| What topics appear most throughout the book? | Sea life, whaling, fate, nature |

**END OF THE PROJECT**


