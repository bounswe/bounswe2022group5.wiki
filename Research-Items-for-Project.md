Here are some major research topics regarding project description:

## Ontologies; DBPedia and many medical ontologies:

- **Medical Ontologies:**
Ontology is defined as a set of concepts and categories in a subject area or domain that shows their properties and the relations between them. Therefore, a medical ontology is the set of concepts of medical terminologies and the relations between them.  Medical ontology enables the sharing of medical knowledge. In our Medical Experience Sharing Platform Project, such medical knowledge must be provided to the users. Therefore, use of a medical ontology will provide this knowledge to our platform. 

To give an idea of what an ontology is, a small example of a medical ontology is visualized below:

<img width="450" alt="Medical-ontology-for-the-concept-fever-derived-from-AOD95-medical-coding-scheme" src="https://www.researchgate.net/profile/Selvakumar-Manickam/publication/11745340/figure/fig1/AS:601618751946756@1520448496048/Medical-ontology-for-the-concept-fever-derived-from-AOD95-medical-coding-scheme.png">



- **DBPedia:**


...


**Resources:** [Oxford Living Dictionary]( https://www.oxfordlearnersdictionaries.com/definition/english/ontology?q=ontology), [National Library of Medicine]( https://pubmed.ncbi.nlm.nih.gov/28679876/#:~:text=Ontology%2C%20in%20the%20field%20of,may%20deteriorate%20the%20results'%20quality.) , [ResearchGate]( https://www.researchgate.net/figure/Medical-ontology-for-the-concept-fever-derived-from-AOD95-medical-coding-scheme_fig1_11745340) 


## Requirements template and useful tips from previous repositories:

...


## Telegram’s Chatbot API:

<i>First of all, what is a chatbot?<i/>

A chatbot is a type of software that can help customers by automating conversations and interacting with them through messaging platforms. Chatbots are used in dialog systems for various purposes including customer service, request routing, or information gathering. Most chatbots are accessed online via website popups or through virtual assistants.
 

<i>So, what are the advantages and disadvantages of chatbots?<i/>

Advantages:
- Chatbots help you get to know the customers. They figure out what the customer needs and what their questions are. Thus, action can be taken.
- Chatbots offer customer service at any given time, 7/24. The customer can find answers to their questions in just a matter of time with the help of chatbots without a need for waiting.
- Chatbots optimize the costs and the time spent. From the perspective of the customer, they spent less time for solutions while seeking through the internet since they can get answers instantly. From the perspective of the company, they spent less money on live-support since one bot can be cheaper than several human supporters.

Disadvantages:
- Chatbots are not human agents. Since they have a limited understanding of queries, they may suffocate at some point. The problem can be solved with an improved AI.
- Chatbots need regular revision, maintenance, and optimization just like any other software. When you think of their knowledge base should grow with every new customer, maintenance becomes a priority.

...

Resources: [Chatbot Wikipedia](https://en.wikipedia.org/wiki/Chatbot), [Aivo](https://www.aivo.co/blog/advantages-and-disadvantages-of-chatbots), [Telegram](https://core.telegram.org/bots/api)



## W3C Web Annotation Data Model:

In its literal meaning, **annotation** is _the practice and the result of adding a note or gloss to a text, which may include highlights or underlining, comments, footnotes, tags, and links_. In physical documents, an annotation can be writing within the page of a book or highlighting a line in the book.

In the digital context, it is the act of creating associations between distinct pieces of information, and it is a pervasive activity online in many guises. For example, comments about shared photos or videos, reviews of products, or even social network mentions of web resources can be considered as **web annotations**.

Annotations can be used to "provide a trace of use; third party commentary; information sharing; information filtering; semantic labeling of document content; and enhanced search". Annotations can help readers discover new content by subscribing to annotation feeds. They can also share annotations, thereby creating communities of common interests. Publishers can use annotations to add value to their content.

When we look at annotation tools and services; mosaic browser that was released in 1993 had support for annotations. Third Voice was an annotation service during 1999-2001. Predating this, there have been other open-source annotation apps: CritSuite, JotBot, ComMentor and Xanadu. Angel-funded Fleck existed during 2006-2008. At the 2013 I Annotate Conference, many new services were presented: Domeo, Maphub, Pelagios, Authorea, dotdotdot, Hypothes.is. 

To standardize the use and the structure of these web annotations, World Wide Web Consortium (W3C) which is the main international standards organization for the World Wide Web, announced the W3C Web Annotation Data Model on February 23rd, 2017.

The Web Annotation Data Model specification describes a structured model and format to enable annotations to be shared and reused across different hardware and software platforms. The specification provides a specific JSON format for ease of creation and consumption of annotations based on the conceptual model that accommodates many different use cases.

The Web Annotation Data Model is defined using the following basic principles:
* An Annotation is a rooted, directed graph that represents a relationship between resources.
* There are two primary types of resource that participate in this relationship, Bodies and Targets.
* Annotations have 0 or more Bodies.
* Annotations have 1 or more Targets.
* The content of the Body resources is related to, and typically "about", the content of the Target resources.
* Annotations, Bodies and Targets may have their own properties and relationships, typically including creation and descriptive information.
* The intent behind the creation of an Annotation or the inclusion of a particular Body or Target is an important property and represented by a Motivation resource.

<p align="center">
  <img width="450" alt="Structure of W3C Web Annotation Data Model" src="https://upload.wikimedia.org/wikipedia/commons/c/cc/Web-anno-intro.png?20200406130409" title="W3C Web Annotation Data Model"> 
</p>

#### Basic Annotation Model:

```
{
  "@context": "http://www.w3.org/ns/anno.jsonld",
  "id": "http://example.org/anno1",
  "type": "Annotation",
  "body": "http://example.org/post1",
  "target": "http://example.com/page1"
}
```
#### References
- https://en.wikipedia.org/wiki/Text_annotation
- https://www.w3.org/TR/annotation-model/
- https://en.wikipedia.org/wiki/World_Wide_Web_Consortium
- https://web.hypothes.is/blog/annotation-is-now-a-web-standard/
- https://commons.wikimedia.org/wiki/File:Web-anno-intro.png
- https://devopedia.org/web-annotation#qst-ans-1
- https://devopedia.org/web-annotation#qst-ans-2 




