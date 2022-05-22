# SUPI: Sensor Usage Patterns in IoT

**Ben Klein**, *Affiliation1, Country1 and Affiliation2, Country2*, Email
**Abasi-amefon Affia**, *Affiliation, Country*, Email

**Abstract:** SUPI scans for patterns of sensor library usage in IoT projects.

**Link:** TBD

***

### 1. Introduction

SUPI is aimed at finding patterns of usage in code targeted at IoT-centered device usage. Using WoC we can find usages of sensor libraries in code and report findings on Popularity, Discovery, Reuse, Vulnerabilities, etc. 

### 2. Methodology

Step 1: Find usages of sensor libraries. For the hackathon and a limited time frame, we will be focusing on Arduino projects as they are relatively easy to identify and pick out given their file extension and paradigms.

Given a set of Arduino code files, we can scan for library imports and usage of library functions. For the short timeframe, we will look for a select few specific libraries and functions to identify flaws. Once we've found one, we can build a search for that flaw and find other instances of it.

Now that we have data on potential programming vulnerabilities, we can report these to the original developers.

### 3. Preliminary Findings

1. We found usages of the LoRa.h sensor library Arduino compatible projects. Findings are available here [link].
2. In a sample .ino file for the Arduino compatible code we found a misuse case in the usage of the LoRa.begin() function
3. Searching through our file sample we found similar mistakes across our LoRa.h sensor findings  
4. Created graphs of our findings.

TODO

### 4. Challenges

1. Issues with Neo4j when labelling functions


TODO

### 5. Future Work

TODO

### References

TODO
