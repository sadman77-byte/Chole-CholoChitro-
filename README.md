# 🎬 Chole Cholochitro (Moving Pictures)

Prototype :

https://effortless-tiramisu-fe1706.netlify.app/

## 📌 About The Project
**Chole Cholochitro** is a unique, massively aggregated legal streaming platform designed for true cinephiles and knowledge seekers. This application entirely bypasses mainstream trending content and focuses exclusively on classic, timeless, and alternative media. 

Our goal is to provide a unified platform where users can legally stream millions of movies, TV series, and documentaries curated from diverse, high-quality alternative sources.
Codes to extract:
Termux setup:
termux-setup-storage
Search common locations
ls ~/storage/shared/Download
ls ~/storage/shared/downloads
ls /sdcard/Download
ls /storage/emulated/0/Download
ls ~/storage/downloads
ls /sdcard/termux     # or wherever you saved it
cp /sdcard/termux/* .gz ~/
ls                    # you should see the .gz file now
Termux home folder:
cp ~/storage/shared/Download/yourfilename.ovpn ~/
# or try this if above doesn't work:
cp /sdcard/Download/yourfilename.ovpn ~/
Last step:
openvpn --config yourfilename.ovpn
Within running vpn find smb client :
pkg install samba -y
# List shares (for SHARE1)
smbclient -L //10.48.176.15 -U claire%Password123!
Inside the smb:
ls
get flag1.txt
exit
cat flag1.txt
Setup to make an app:
1. termux-setup-storage
2. pkg update && pkg upgrade
3. pkg install python
4. python --version
5. mkdir movie-ai
cd movie-ai
6. mkdir data
7. ls /storage/emulated/0/Download/file.gz
8. cd Termux77
9. ls
10. python --version
11. pkg install python
12.  nano read.py
13. import gzip
file_path = "websitesearch77.gz"
with gzip.open(file_path, "rt", encoding="utf-8", errors="ignore") as f:
    for i in range(20):

        line = f.readline()

        print(line)

14. CTRL + O

ENTER

CTRL + X

15. Save modified buffer?

Y Yes

N No

16. python read.py

17. nano read.py

18. import gzip
file_path = "websitesearch77.gz"
with gzip.open(file_path, "rt", encoding="utf-8", errors="ignore") as f:
    for line in f:
        if "Video Tutorials Download, Antivirus, Search bar" in line.lower():
            print(line)

19. python read.py

20. movie (movie related texts)

21. file_path = "Hoichoi, Hotstar, Natgeo, Viki, and Chorki (1).gz"

&

file_path = "IMDB (1).gz"

22. import gzip
file_path = "Hoichoi, Hotstar, Natgeo, Viki, and Chorki (1).gz"
with gzip.open(file_path, "rt", encoding="utf-8", errors="ignore") as f:
    for i in range(20):

        line = f.readline()

        print(line)

23. CTRL + O

ENTER

CTRL + X

24. python read.py

25. WARC/1.0

Content-Length:

movie

actor

review

(Text)

26. officially Common Crawl data process

27. nano read.py

28. import gzip
file_path = "Hoichoi, Hotstar, Natgeo, Viki, and Chorki (1).gz"
with gzip.open(file_path, "rt", encoding="utf-8", errors="ignore") as f:
    for line in f:
        line = line.lower()
        if "movie" in line or "series" in line or "actor" in line:
            print(line)

29. CTRL + O

ENTER

CTRL + X

30. python read.py

31. ✅ filtering শুরু হয়েছে

✅ AI dataset তৈরি শুরু হয়েছে

32. file *.gz

33. gzip compressed data/

WARC

PDF

HTML

34. gzip -dc "Hoichoi, Hotstar, Natgeo, Viki, and Chorki (1).gz" | head

35. CC-MAIN-2025-18-00000.warc.wet.gz✅

36. crawl-data/CC-MAIN-2025-18/segments/.../file.warc.wet.gz✅

37. gzip -dk "wet.paths (1).gz"

38. wet.paths (1)

39. head "wet.paths (1)"

40. crawl-data/CC-MAIN-2025-18/segments/...warc.wet.gz

41. pkg install wget

42. wget https://data.commoncrawl.org/

43. head -1 "wet.paths (1)"

44. crawl-data/CC-MAIN-2025-18/segments/12345/wet/file.warc.wet.gz

45. mkdir -p /data/data/com.termux/cache/apt/archives/partial

46. pkg update

47. pkg install wget

48. wget --version

49. wget https://data.commoncrawl.org/crawl-data/CC-MAIN-2026-17/segments/1775805908305.14/wet/CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz

50. Downloaded (1 technique)

51. ls(+).warc.wet.gz

52. file_path = "CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz"

53. apt update

54. apt install wget

55. wget --version

56. cd /storage/emulated/0/Download/termux77

57. https://data.commoncrawl.org/crawl-data/CC-MAIN-2026-17/segments/1775805908305.14/wet/CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz

58. Downloaded (2 technique)

59. cd /storage/emulated/0/Download

60. ls

61. file_path = "CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz"

62. python read.py

63. cd /storage/emulated/0/Download

64. nano read.py

65. import gzip
file_path = "CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz"
with gzip.open(file_path, "rt", encoding="utf-8", errors="ignore") as f:
    for i in range(50):

        line = f.readline()

        print(line)

66. CTRL + O

ENTER

CTRL + X

67. python3 read.py

68.WARC/1.0

Content-Length:

Netflix

movies

streaming

69. nano read.py

70. import gzip
file_path = "CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz"
keywords = ["movie", "netflix", "series", "actor", "drama"]
with gzip.open(file_path, "rt", encoding="utf-8", errors="ignore") as f:
    for line in f:
        text = line.lower()
        for word in keywords:
            if word in text:
                print(line)

                break

71. CTRL + O

ENTER

CTRL + X

72. python3 read.py

73. import gzip
file_path = "CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz"
keywords = ["movie", "netflix", "series", "actor", "drama"]
output = open("movies.txt", "a", encoding="utf-8")
with gzip.open(file_path, "rt", encoding="utf-8", errors="ignore") as f:
    for line in f:
        text = line.lower()
        for word in keywords:
            if word in text:
                output.write(line)

                break
output.close()

74. python3 read.py (1technique)

75. Alternative-----pwd

76. ls

77. nano read.py

78. CTRL + O

ENTER

CTRL + X

79. python3 read.py

80. 

80. nano read.py

81. import gzip
file_path = "CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz"
with gzip.open(file_path, "rt", encoding="utf-8", errors="ignore") as f:
    for i in range(20):

        line = f.readline()

        print(line)

82. CTRL + O

ENTER

CTRL + X

83. python3 read.py

84. If error

import gzip
file_path = "CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz"
keywords = ["movie", "netflix", "series", "actor", "drama"]
output = open("movies.txt", "a", encoding="utf-8")
with gzip.open(file_path, "rt", encoding="utf-8", errors="ignore") as f:
    for line in f:
        text = line.lower()
        for word in keywords:
            if word in text:
                output.write(line)
                break
output.close()

85. If error

86. echo 'print("hello")' > test.py

87. python3 test.py

88. echo 'import gzip

f=gzip.open("CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz","rt",encoding="utf-8",errors="ignore")

print(f.readline())

print(f.readline())

print(f.readline())

f.close()' > read.py

89. python3 read.py

90. echo 'import gzip

f=gzip.open("CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz","rt",encoding="utf-8",errors="ignore")

for line in f:

    if "movie" in line.lower():

        print(line)

f.close()' > movie.py

91. python3 movie.py

92. movie

93. echo 'import gzip

f=gzip.open("CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz","rt",encoding="utf-8",errors="ignore")

out=open("movies.txt","w",encoding="utf-8")

for line in f:

    if "movie" in line.lower():

        out.write(line)

f.close()

out.close()' > save.py

94. python3 save.py

95. ls

96. head movies.txt

97. Working test

echo 'print("python works")' > test.py

python3 test.py

98. mkdir -p /storage/emulated/0/Download/NetflixAI/data

99. mkdir -p /storage/emulated/0/Download/NetflixAI/scripts

100. mkdir -p /storage/emulated/0/Download/NetflixAI/output

101. mv "/storage/emulated/0/Download/CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz" "/storage/emulated/0/Download/NetflixAI/data/"

102. cd /storage/emulated/0/Download/NetflixAI/scripts

103. echo 'import gzip

f=gzip.open("/storage/emulated/0/Download/NetflixAI/data/CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz","rt",encoding="utf-8",errors="ignore")

out=open("/storage/emulated/0/Download/NetflixAI/output/movies.txt","w",encoding="utf-8")

for line in f:

    if "movie" in line.lower():

        out.write(line)

f.close()

out.close()

print("DONE")' > read.py

104. python3 read.py

105. DONE

106. head /storage/emulated/0/Download/NetflixAI/output/movies.txt

107. ✅ Common Crawl read করেছ

✅ movie-related text filter করেছ

✅ dataset save করেছ

✅ organized AI project structure বানিয়েছ

108. find /storage/emulated/0/Download -name "*.gz"

109. /storage/emulated/0/Download/NetflixAI/data/CC-MAIN....gz

110. echo 'import gzip

f=gzip.open("/storage/emulated/0/Download/NetflixAI/data/CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz","rt",encoding="utf-8",errors="ignore")

for i in range(20):

    print(f.readline())

f.close()' > read.py

111. python3 read.py

112. WARC/1.0                                                                                                                                                                                                            WARC-Type: warcinfo                                                                                                                                                                                                   WARC-Date: 2026-04-23T06:52:36Z                                                                                                                                                                                       WARC-Filename: CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz                                                                                                                                                 WARC-Record-ID: <urn:uuid:9e270f90-51c3-4db2-ab4b-0c46aab3043e>                                                                                                                                                      Content-Type: application/warc-fields                                                                                                                                                                                 Content-Length: 369                                                                                                                                                                                                                                                                                                                                                                                                                                             Software-Info: ia-web-commons.3.0.3-SNAPSHOT-20260407091618                                                                                                                                                          Extracted-Date: Thu, 23 Apr 2026 06:52:36 GMT                                                                                                                                                                         robots: checked via crawler-commons 1.7-SNAPSHOT (https://github.com/crawler-commons/crawler-commons)                                                                                                                isPartOf: CC-MAIN-2026-17                                                                                                                                                                                             operator: Common Crawl Admin (info@commoncrawl.org)                                                                                                                                                                   description: Wide crawl of the web for April 2026                                                                                                                                                                     publisher: Common Crawl                                                                                                                                                                                                                                                                                                                                                                                                                                         WARC/1.0                                                                                                                                                                                                              WARC-Type: conversion                                                                                                                                                                                                 

113. echo 'import gzip

f=gzip.open("/storage/emulated/0/Download/NetflixAI/data/CC-MAIN-20260410081153-20260410111153-00009.warc.wet.gz","rt",encoding="utf-8",errors="ignore")

out=open("/storage/emulated/0/Download/NetflixAI/output/movies.txt","w",encoding="utf-8")

for line in f:

    if "movie" in line.lower():

        out.write(line)

f.close()

out.close()

print("DONE")' > movie_extract.py

114. python3 movie_extract.py

115. DONE

116. head /storage/emulated/0/Download/NetflixAI/output/movies.txt

117. Result---save

WET file

Extracted dataset

movie_extract.py

118. If error movies.txt

echo 'query=input("Search: ")

f=open("/storage/emulated/0/Download/NetflixAI/output/movies.txt","r",encoding="utf-8",errors="ignore")

for line in f:

    if query.lower() in line.lower():

        print(line)

f.close()' > search.py

119. python3 search.py

120. movie

121. Comes 'result'

122. pkg install zip

123. cd /storage/emulated/0/Download

zip -r NetflixAI.zip NetflixAI

124. Also movies.txt

movie_extract.py

search.py

125. Set cache:

mkdir -p $PREFIX/var/cache/apt/archives/partial
----The End-----
## ✨ Key Features
*   **No Trending Content:** Strictly free from current trending mainstream movies.
*   **Massive Library:** Guaranteed addition of 2,000,000 (2 Million) free, legal streaming links in each section.
*   **Universal Subtitles:** Built-in subtitle support for all languages across all media.
*   **Global Documentaries:** A dedicated, comprehensive collection of documentaries from every country in the world.
*   **Automated Data Fallback Mechanism:** Intelligent processing of missing data (like missing files or IMDb ratings) using automated fallback archives.

## 📡 Content Sources
All content is aggregated legally from the following platforms and categories:
*   TMDB (The Movie Database)
*   YouTube
*   Internet Archive
*   National Geographic (NatGeo)
*   Vice
*   Discovery Channel
*   BBC
*   Al-Jazeera
*   Oscar-Winning Masterpieces
*   Timeless & Classic Cinema
*   Various Alternative Media Outlets

## 🛠️ Installation & Setup (Developer Guide)

1.  **Primary Data Integration:**
    *   Extract and integrate the primary provided `.zip` file into the root directory. 
    *   This zip file contains the core database and streaming links.

2.  **Fallback Data Handling:**
    *   During runtime, the application will verify files and fetch IMDb ratings.
    *   **Conditional Fallback:** If a specific file or IMDb rating is missing from the primary zip archive, the system will automatically inject and utilize the secondary provided backup file to fill in the missing gaps.

## ⚖️ Legal Disclaimer
All media provided within **Chole Cholochitro** is sourced through legal, open-source, or publicly available free-to-stream APIs and archives. The platform does not host pirated content.
<img width="1080" height="2400" alt="1000122957" src="https://github.com/user-attachments/assets/45599dde-6850-4038-bf46-5657053171d3" />
<img width="1080" height="2400" alt="1000122956" src="https://github.com/user-attachments/assets/66d8e1d5-fc0a-419f-bd68-82542fd05d6d" />
<img width="1080" height="2400" alt="1000122955" src="https://github.com/user-attachments/assets/088eded4-deec-4887-99f9-c16a7fd9d2ea" />
<img width="1080" height="2400" alt="1000122954" src="https://github.com/user-attachments/assets/01f2db22-2010-4d35-93c2-f9df572329d7" />
<img width="1080" height="2400" alt="1000122953" src="https://github.com/user-attachments/assets/82d74b66-46a2-4aa0-b773-f9cc7d7cb1ec" />
<img width="1080" height="2400" alt="1000122952" src="https://github.com/user-attachments/assets/cc43972b-c308-4805-a4f4-9b088142d264" />
<img width="1080" height="2400" alt="1000122951" src="https://github.com/user-attachments/assets/c012f4c2-c569-491e-973d-df2997e7136c" />
<img width="1080" height="2400" alt="1000122950" src="https://github.com/user-attachments/assets/ea8d73fe-1b6d-4b3f-81b7-48a0159f52cd" />
<img width="1080" height="2400" alt="1000122949" src="https://github.com/user-attachments/assets/6a89054b-6d3c-4729-917b-5b3583c48ae5" />
# Chole-CholoChitro-
“Linguistics student builds AI-powered media platform”
This is a free movies and tv series streaming app by leveraging many servers.
https://clccitr-bhaanddaar--mahbubarowshan5.replit.app 

Alternative :
https://media-universe--redeezarinsubah.replit.app
