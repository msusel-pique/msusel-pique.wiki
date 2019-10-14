# Overview
The goal of the MSU Software Engineering Lab's Software Quality Project is to build a robust software quality measurement tool (specifically focused on the quality of software security) that can be functionally integrated into a living software project. In other words, we are taking a purely academic framework and making it work in the real world. Currently, this is based off of the QATCH (Quality Analysis Tool Chain) framework. This project is a fork of the QATCH project found from QuthEceSoftEng's [GitHub](https://github.com/AuthEceSoftEng/qatch) and [website](http://83.212.105.167:8080/OnlineProjectEvaluator/). This is a grant-funded project overseen by [Dr. Clemente Izurieta](http://www.cs.montana.edu/directory/1524206/clemente-izurieta).

# Introduction
"The subjectivity that underlies the notion of quality does not allow the design and development of a universally accepted mechanism for software quality assessment."
--[QATCH - An adaptive framework for software product quality assessment](https://www.sciencedirect.com/science/article/pii/S0957417417303883)

Analogous to the subjective nature of what separates good writing from bad writing in the literary and journalism fields, the elements of how to write high quality code are subjective. Within that subjectivity, though, there have emerged agreed upon standards for what makes good syntax in code the same way there are right and wrong ways to employ punctuation and sentence structure in prose. But moving beyond the first layer of raw syntax, judging what makes great software from poor software becomes much murkier especially as the size of the software project grows.

To address this, the International Organization for Standardization (ISO) has created eight categories that make up a holistic view of the categories for software quality:
1. Functional Stability 
2. Performance Efficiency
3. Compatibility
4. Usability
5. Reliability
6. Security
7. Maintainability
8. Portability

Each of these characteristics has a further subset of properties that make up that characteristic. For example, security can be broken down into: 
1. Confidentiality: degree to which a product or system ensures that data are accessible only to those authorized to have access.
2. Integrity: degree to which a system, product or component prevents unauthorized access to, or modification of, computer programs or data.
3. Non-repudiation: degree to which actions or events can be proven to have taken place, so that the events or actions cannot be repudiated later.
4. Accountability: Degree to which the actions of an entity can be traced uniquely to the entity.
5. Authenticity: Degree to which the identity of a subject or resource can be proved to be the one claimed.

Again, these subset properties come from the [ISO 25010 definition of software quality](https://iso25000.com/index.php/en/iso-25000-standards/iso-25010).

These properties are then measured by tools, the lowest layer of the software quality abstraction.

<br />
![Software Quality graph](https://ars.els-cdn.com/content/image/1-s2.0-S0957417417303883-gr2.jpg)

_Source: [QATCH - An adaptive framework for software product quality assessment](https://www.sciencedirect.com/science/article/pii/S0957417417303883)_
<br />

As the image illustrates, there is not a 1:1 relationship between any of the levels of tool -> property -> characteristic. For example, measuring the total lines of code of a project (which would be a tool) is relevant to inferring security (a larger project likely exposes more vulnerabilities) as well maintainability (a larger project is less maintainable). Therefore, the QATCH framework is a connected graph wherein a node shares an edge with all of its parent-layer nodes and all of its child-layer nodes. What makes each property and characteristic unique is the relative weights it assigns to each of the connecting edges.

# Recommended Reading
## Articles
* [The Coming Software Apocalypse](https://www.theatlantic.com/technology/archive/2017/09/saving-the-world-from-code/540393/), _The Atlantic_, Sep 26, 2017.
* [How Many Millions of Lines of Code Does it Take?](https://www.visualcapitalist.com/millions-lines-of-code/), _Visual Capitalist_, Feb 8, 2017.

## Academic Papers
* QATCH - An adaptive framework for software product quality assessment
* The Correspondence between Software Quality Models and Technical Debt Estimation Approaches
* An Industry Perspective to Comparing the SQALE and Quamoco Software Quality Models
* Benchmark-based Aggregation of Metrics to Ratings
* How to Evaluate Meta-Models for Software Quality?
* Adapting Software Quality Models: Practical Challenges, Approach, and First Empirical Results
* Decision making with the analytic hierarchy process
