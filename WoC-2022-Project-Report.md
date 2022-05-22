# SUPI: Sensor Usage Patterns in IoT

**Ben Klein**, bklein3@vols.utk.edu 
<!---  *Affiliation1, Country1 and Affiliation2, Country2* --->
**Abasi-amefon Affia**, amefon.affia@ut.ee 
<!---*Affiliation, Country*, Email --->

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

1. We found usages of the LoRa.h sensor library Arduino compatible projects. Sample project findings are available [here](#https://github.com/woc-hack/supi/blob/main/data/lora_users.txt) with sample `.ino` files discovered from these projects [here](https://github.com/woc-hack/supi/blob/main/data/ex_lora).
2. In a sample .ino file for the Arduino compatible code we found a misuse case in the handling of `LoRa.begin()` function
3. Searching through `.ino` files in our LoRa.h Arduino compatible projects list, we found [18 occurrences](#https://github.com/woc-hack/supi/blob/main/data/export_1.csv) of similar mistakes.
4. Created graphs of our findings.

![](https://github.com/woc-hack/supi/blob/main/img/relationship.png)


### 4. Challenges

1. Issues with Neo4j when labeling functions. We lose data.

 ![](https://github.com/woc-hack/supi/blob/main/img/before3.jpg)|![](https://github.com/woc-hack/supi/blob/main/img/after3.jpg) 

2. Large dataset crashes the browser while returning results
 
```MATCH (n) where n.named = true
call apoc.create.addLabels([ id(n) ], [ toString(n.lpa) ]) yield node
//with node//optionallyremove node.lpa
return node 
```

So we had to work around the lack of Neo4J labelling with our own query:
```
MATCH (n) where n.named = true
call apoc.create.addLabels([ id(n) ], [ toString(n.type) ]) yield node return null
```




### 5. Future Work

1. Correlate with CVEs to find vulnerable libraries 
2. Determine the popularity of IoT project platforms and trace the popularity of libraries being used



### References

WoC, Neo4J, NetworkX

https://github.com/utk-se/WorldSyntaxTree