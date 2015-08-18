*title page*


- - DISCLAIMER - -

This report is submitted as part requirement for the MSc Degree in Financial Computing at University College London. It is substantially the result of my own work except where explicitly indicated in the text.

The report will be distributed to the internal and external examiners, but thereafter may not be copied or distributed except with permission from the project host organisation.

- - DISCLAIMER - -

 
Table of Contents
1.	Introduction	3
2.	Background Information and Related Work	6
2.1.	Initial requirements and project goals	6
2.2.	Functional purpose of the RFQ messaging process	6
2.3.	Architectural views	6
3.	Requirements and Analysis	9
3.1.	Detailed requirements analysis	9
3.2.	Functional requirements	9
3.3.	Non-functional requirements	9
3.4.	Requirements summary	9
3.4.1.	Specific requirements – email chain	13
4.	Design and Implementation	14
4.1.	Design process	14
4.2.	Solution proposal	14
4.3.	New classes	15
4.4.	Unit tests	15
4.5.	Market configurations	15
5.	Testing	17
5.1.	Unit	17
5.2.	Integration	18
5.3.	Performance	18
5.4.	Testing Summary	19
6.	Conclusions	19
7.	Evaluation	20

 
1.	Introduction

Make the aims and objectives of the project very clear at the start of your report. Make it clear what problem you are aiming to solve and why it is important. If appropriate, make it clear what is in-scope and what is out-of-scope for your project. 
Write about the context in which your work fits. You should provide enough background to the reader for them to understand what the project is all about. For example: What problem are you solving? Why are you solving it? How does this relate to other work in this area? What work does it build on? Your reader is technically literate, but may not understand in detail the area of your project or any tools or building blocks you’ve used, so help them understand. 
– Outline the problem you are working on, why it is interesting and what the challenges are.
The team is replacing a legacy system that deals with messaging and data handling between different services within the bank’s in-house Bond/CDS dealing app. As the bond market is a quote-driven market, rather than there being a central trading book at an exchange, the market consists of a number of dealers that facilitate trading by providing quotes – combinations of a price and a volume to buy or sell a particular asset. These can either be done via market contributions, where dealers publish quotes to a market, without a particular client in mind, or via quote requests, where a client (typically a portfolio manager or trader) asks a dealer to provide a price, given a requested volume. The motivation to send private requests to dealers is that traders looking to make large traders are looking for a narrower spread, whilst a liquidity provider would be happy to make such deal, provided the volume is large enough.
Typically, an external trader would request a quote from a number of dealers at various institutions, in order to gauge an understanding of the spread and the depth of the market, and then make a decision to trade based on the (temporarily) binding quotes. We are interested in the data object that contains one of these messages, a request for quotation (RFQ), and the project revolves around the information exchange between the market and the bank’s dealers.
– List your aims and goals. An aim is something you intend to achieve (e.g. learn a new programming language and apply it in solving the problem), while a goal is something specific you expect to deliver (e.g. a working application with a particular set of features).
The main goal is to replace the object that is used to transfer the quotation data between the market gateways and the RFQ manager. The market gateways are provided by a 3rd party software vendor, and facilitate information exchange between the live markets and the bank’s internal systems. The RFQ manager is the bank’s own component, which coordinates information flow to the app GUI, a number of enrichers that add relevant information about the client/market/product, and the trade database which stores all interactions for the bank’s own use as well as compliance requirements. As we work on both the incoming and outgoing messages, the scope covers both the quote requests, as well as the dealer’s responses back to the clients. 
The current system uses a weakly typed data structure to hold the RFQ data, according to a number of market-specific configuration files that guide how the objects are populated. Our goal, replacing this generic structure with a strongly typed C# object, thus involves a detailed investigation into the relevant data to be transferred, in terms of how the objects are populated, what product and market-specific information is added and how they are interpreted.
Two secondary goals are also explored, related to the messaging; using Protobuf binary serialization to reduce the message payload size from the current XML strings, and moving from Tibco Rendezvous messaging to Tibco Enterprise Messaging System. All three technologies relevant to the secondary goals are already in use elsewhere within the codebase, so our focus is on making efficient use of them, rather than understanding the implementation details.
– Give an overview of how you carried out the project (e.g., an iterative approach).
The analysis phase was mostly carried out as a group, focusing on one process at a time, with individuals looking at a different practical implementation, commonly splitting the investigation in terms of the type of message (new, update, close). The development work was completed using agile methods and focused on test-driven development, with daily briefings within the team to coordinate the workflow, and meetings with our manager to provide oversight of the project.
The integration testing phase was a key part of the project, however our focus there was not on acquiring a detailed understanding of how the different build agents work, how different servers (development, user acceptance testing, production) are set up and how our work could be tested and implemented at the large scale. Instead, during the integration testing phase the credit team developers set up much of the infrastructure for us, as this was well away from the scope of our project. What this report does focus on is the step-by-step implementation of our solution, what was successfully tested and what is left for the credit team deploy after the handover.
The work has been done as a team of three, with Liu Youshu as the lead developer, Xu Sheng as what(?) and myself as developer and team leader. As team leader, I was the main point of contact to the rest of the credit team – this consisted of discussing the requirements, keeping our managers and senior developers up-to-date on our progress and seeking advice when necessary.
– A brief overview of the rest of the chapters in the report (a guide to the reader of the overall structure of the report).
This chapter is relatively short (2-4 pages) and must leave the reader very clear on what the project is about and what your goals are.
There are some other chapters in this report too, have a look! Will do this last.
Analysis: investigating the current codebase to create detailed sequence diagrams of the existing processes, build a comprehensive table of the relevant payload information and understand the relevant architecture as a whole, to aid the design-phase
Design: Creating a thorough plan for the replacement object(s), ensuring that there is a way to capture all relevant data in a strongly-typed object that offers the flexibility to work on all markets, for all relevant products, keeping in mind the gateways will evolve as the bank connects to new markets and adopts new products.
Implementation: Working as a team, using agile principles and test-driven development – outlining the tasks to be done, writing unit tests for each class to be changed, and working our way through the responsibility chain to prepare for integration and user acceptance testing.
Testing: todo

 
2.	Background Information and Related Work
Describe any preparatory work you needed to do. Some projects involve detailed requirements capture, and some the requirements are essentially handed to you. If you had to do detailed requirements capture (e.g. a survey of potential users, etc.), then this might be described in some detail. If you didn’t do detailed requirements capture, then just summarise the requirements. 
The high-level objective for the project – replacing a weakly-typed data structure with a strongly typed object – was set by the credit team at the bank. This served as the guiding goal for all our work, but the detailed requirements were drafted by the team, following technical investigation of the system and a business-level understanding of the purpose of an RFQ and the associated requirements.
2.1.	 Initial requirements and project goals
<Description of the initial high-level requirement of moving to a strongly-typed C# object rather than a collection of dictionaries with key/value pairs.>
2.2.	 Functional purpose of the RFQ messaging process
Description of:
-	What an RFQ is
-	What is important
-	What might not be important
-	What detail is included
-	Which details are market-specific and which are universal
-	How many markets there are (understanding the frequency of new market additions etc)

2.3.	 Architectural views
<architecture view of the E-Trading Bond Architecture and a paragraph or two on what is going on there + what we’re interested in and what we’re not>

<Architecture view of the Markets – Gateways (Ion) – Gateway Adapters – Rfq Manager – GUI/DB/CC and several accompanying paragraphs, without focused detail at this point)


– Outline and reference the sources of information you are drawing on (papers, books, websites, etc.). State how each relates to your work.
	Prop software, bank codebase, what’s there for us, what’s already there for us and what freedoms we have in coming up with our own solution
	
	 The bank’s internal wiki pages were used as a starting point to understand the system. Starting from the architectural view and looking at the relevant components in more detail, and then actually finding the relevant code, running the app locally, using the existing tools to simulate messages, and debug the system through breakpoints. The outcome of this, coupled with closely following the dependency injection configurations allowed us to produce detailed sequence diagrams to illustrate the messaging process. These are split by type and solution – there are three different types of incoming messages (new, update, close) and a single outgoing type (response) and both are dealt with in the Gateway Adapters and the RFQ Manager.
New, update, and closing messages are similar in structure, with some minor differences in terms of the specific pieces of information relayed. The sequence diagrams for the three look very similar but the update and close processes take some extra steps, as they correspond to an already-existing RFQ. Dealer responses on the other hand are distinctively different from the first three, as the response message contains very different data and from an internal system perspective provides a very different function.
Beside the system architecture and the lower-level architecture relevant to our project, the message handlers were inspected in detail to collate the requirements in terms of information that the object needs to hold. This was put together as a spreadsheet, with the relevant data fields, their types and aliases, and a column for each product and market adapter indicating the relevance.
The spreadsheet approach was a useful organisational tool, as there were four main markets, and 26 different products, each detailed in an XML configuration file. A simple visual representation allowed us to identify patterns, spot anomalies and have a reference to look back at our requirements.
Type	name	mapName	Market1-Bond	Market1-CDS	Market1-HYBond	Market2-Bond	Market2-CDS
string	id	rfqId	x	x	x	x	x
int	creditCheck	cCheck			x		
bool	isOpen	Open				x	x
double	volume	Sol	x	x	x		
dateTime	settlementDate	Settlement		x			‘settlDate’

One of these spreadsheets, for both incoming and outgoing messages, provided the initial plan for designing the class, and further investigation detailed where exactly each field originates from, were the information was eventually used and whether any served the same purpose but had different names. This allowed us to minimise redundancy and the size of the messaging payload throughout the messaging chain.
In terms of more isolated tasks that were completed, the team spent a considerable amount of time filling gaps in knowledge. This consisted of building a better of understanding of the relevant technologies and practices, whether directly part of the project, or relevant to the development lifecycle. In my case this consisted of initially familiarising myself with Visual Studio and C#, ensuring I understood how to properly use subversion, what dependency injection is and how it is used, how unit tests are created and how mocking is used to break dependencies, what Protobuf is and how our design can make best use of its features, how Tibco messaging (and as background, JMS) operates, as well as refreshing my UML diagrams.
– If relevant, a survey of similar programs or applications to yours, and how yours is differentiated.
N/A
– Outline the software, tools, library code, frameworks and similar that you are using.
You should not include well known things (e.g. HTML or Java) or try to give tutorials on how to use a tool or code library (use references to books and websites for that information). Everything you include should be directly relevant to your work and the relationship made clear. This chapter is likely to be fairly substantial, perhaps 8-10 pages.
 
3.	Requirements and Analysis
– Give the detailed problem statement. 
	Asd
a)	Asd
b)	
3.1.	 Detailed requirements analysis
Description of how we approached assessing tradeoffs in requirements and coming up with appropriate targets.
3.2.	 Functional requirements
Func requirements table
3.3.	 Non-functional requirements
Non-functional requirements table
3.4.	 Requirements summary
Summary on how we came about coming up with the specific requirements, something on the ups and downs of them and a mention that this will be further explored in the Evaluation chapter..


Given the primary goal of creating a strongly-typed object to transfer the RFQ data, and the secondary goals of implementing Protobuf-serialisation and  using Tibco EMS messaging instead of RV, the detailed requirements of how best to 
Analysis of:
Code: How everything is structured – four VS solutions – unity config in Gateways and BondRfq dictate what is going on – strongly typed endpoints in RfqManager – weakly typed endpoints in Gateways
Business: What fields are required, what the purpose of different things are, where the enrichers generate extra information from, what are the use cases in terms of RFQs/dealer responses, trading environment, what is crucial (speed, up to a reasonable point), what I learned about bond trading.

The bond architecture diagram, a stripped down version of the actual in-house architecture diagram illustrates where the project fits in within the app. Our work focused on the communications between the Gateway Adapters and the RFQ manager, with the background research extending towards the GUI as well, in order to better understand the purpose of the system.
*Stripped down version of bond architecture diagram*
The Gateway-RFQ Manager diagram below is a more detailed view on our project, illustrating the messaging process in more depth (will speak more about this once I actually create said diagram).
*Detailed view on things relevant to our project*
The legacy system in place was built around the generic data structure, which consists of a set of dictionaries – one for each primitive type – and a number of converters, handlers and enrichers that operate on the generic data. The main motivations to shift from the weakly typed data structure to strongly typed objects were:
1)	Excessive use of resources – the dictionary-structure is very wasteful in terms of memory, especially when it comes to serializing the data into a string. The XML strings used in the messaging system were very lengthy, for the relatively small amount of information contained
2)	Business requirements – the data structure itself was very accommodating for transferring a variety of types of information, however for a trading application the end goal is to provide a system that is not prone to errors, is effective at highlighting any issues and is fast.
 
Figure 1 - Mock RFQ in its serialized format – 6.5% message, 93.5% boilerplate
The strengths of a weakly typed structure were poorly used, if at all. The various enrichers were simple in functionality, in that they would simply read key/value pairs from market- and product specific configuration files and add them to the GDR’s. While writing the data was made simple, this came with two significant downsides. Reading the data was very error-prone, as the receiving class would need to go through each dictionary entry and know precisely what it was to receive, so a weakly-typed structure was not appropriate at all. Additionally, when refactoring code, the use of reflection is not spotted automatically and there is no guarantee that:
1)	All relevant information is transferred, without manually debugging, and
2)	Unnecessary/redundant information isn’t transferred, increasing the resource requirements
Hence, having a weakly typed data structure and strongly typed reader is error prone and inefficient.
– A structured list of requirements.
As stated, the main requirement was to replace the generic data record with a strongly typed one. Along with this came follow-up requirements based on the type of solution we were after:
1)	Avoid weakly-typed data storage and converters where possible
2)	Maintain correct business logic
3)	Reduce the size of the transferred data to a minimum
4)	Shift to Protobuf for the serialisation format

	Replace the use of a GenericDataRecord with POCO(s) for messaging between the gateway adapters and RFQ manager
	Ease of refactoring!!
	Business logic maintained
	
– Use cases (a use diagram and list of use case titles, with the full use cases appearing in the appendix)
N/A

– Results of analysing the requirements to extract information. For example, data modelling for the data to be stored (ER diagram), views/web pages needed and so on. 
The initial conclusions from the research were as follows, these are detailed and properly justified in the coming chapter:
	Follow existing architecture closely, to adhere to the responsibility chain pattern, thus maximising the robustness of the system and reducing debugging due to unexpected code compatibility issues
	Incoming and outgoing messages are best separated into distinct objects, as they bear little relation to one another, whereas the previous weakly typed format was used for all communications.
The level of detail of the requirements and use cases will depend on the nature of your project. If you are doing a Software Engineering based design and implementation project, then they will need to be done thoroughly. If there is a substantial body of requirements and use cases, then a summary should be provided and the bulk of them should be provided in an appendix section, rather than directly in this chapter. If your project is not Software Engineering oriented, then you still need to describe the requirements you are working to and relevant analysis information. 
The length of this chapter depends on the kind of project, but is often 5-6 pages.
 
3.4.1.	Specific requirements – email chain
 
4.	Design and Implementation
Introductory paragraph.
Design mostly separate from implementation, however we had some iterations later on, following feedback and our own discoveries.
4.1.	 Design process
	Common object for incoming and outgoing messages not an efficient solution, as we initially expected
a)	Very few common fields
b)	A large number of in- or outgoing specific fields
c)	Some potential conflicts/overlap
	Incoming messages originate from several gateways and end up as one strongly-typed object (BondRfq) in the RFQ Manager
a)	Main ambiguity comes from the different markets using different naming conventions and formats – going from the configuration-based mapping to a strongly typed mapping essentially requires a mapping layer to ensure the conversions are correct
	Outgoing messages originate in the same place – a strongly typed object in the RFQ Manager
a)	Very convenient for us, as the messages follow the same structure until they reach the gateway adapters and are enriched with additional details
b)	Created new object, very much following the existing structure of the what object – created a new one to keep the code clean – our object is more related to messaging and the gateway adapters, and hence introducing new things to an object whose main purpose lies within the RFQ Manager would be inappropriate
c)	Enrichers do a number of things within the gateway adapters, very much the inverse of the incoming messages – GDR becomes quite an appropriate solution here, as here flexibility is important, the objects aren’t being sent anywhere, and in fact, the outgoing messages need to be converted to a FunctionRecordEntry, which is the Ion-object and is all done with reflection anyway.
	Following agile methods, it was desirable to be able to implement our solution step-by-step
a)	Initially only change the object, whilst keeping XML
b)	Discovered that dealing with the Ion-objects is difficult to test and verify, so GDR used as an intermediary step
c)	Outgoing messages actually benefit from the flexibility of a GDR – since they all originate from the same strongly-typed class in RFQ Manager and are heavily enriched prior to reaching the Ion bus, it made sense to keep these enrichers in the weakly-typed format (discuss)
d)	Protobuf requires strongly typed objects (no GDR)
e)	Need an XML schema to (de)serialize C# objects – YAGNI?
	Responsibility chain pattern
a)	Wanted to keep the same structure where possible
b)	Mostly this held, which makes it an easy transition for those familiar with the existing system
c)	Protobuf required quite a bit of creative work (Youshu)
4.2.	 Solution proposal 
	IncomingRfq consists of a number of fields (to cover all bond markets and products)
a)	Upside is that there is a single object, which covers all markets, and most likely any new ones – if fields are to be added they will be few and far between
b)	Downside is that there are empty fields in messages from any market, making things somewhat inefficient
c)	However, Protobuf supports optional fields! Messaging is the main bottleneck, and Protobuf eliminates the need to populate empty fields  profit
	OutgoingRfq is almost the same as the BondCacheDataWhatever
a)	New object as the purpose is renewed
b)	A few key differences too  ‘action’ which tells you about the purpose, leads to a switch statement which then picks an appropriate list of actions (string, for example: “customeraccept customeramend” – it would be silly to move this key piece of RFQ Manager logic over to the gateway adapters, hence that conversion is executed before.
c)	Gateway adapters deal very little with OutgoingRfq’s – two reasons.( 1) Enrichers need flexibility (2) Error handling is done using GDR’s, being sent to other proprietary systems and investigating those is beyond our scope
	Solution split into stages, following agile principles
a)	Stage 1 – Use our POCOs as the object to be transferred
b)	Stage 2a – Push the POCOs closer to the Ion-bus
c)	Stage 2b – Implement Protobuf-messaging
d)	Stage 3 – Merge 2a and 2b
e)	Stage 4 – Eliminate the GDR as an intermediary conversion between CustomRecord and IncomingRfq
	This allows us to make small changes, test them and move on, and increases our chances of having something useful to hand over, rather than a complete system that ‘almost’ does the job
<Architecture view corresponding to the one from chapter 2 – Background information>

4.3.	 New classes
	Overview of the new classes
a)	Boring ones, briefly mention (constructor change-only, RfqIdProviders, etc)
b)	Mildly interesting ones – temporary classes, or ones that have some business logic which needs careful testing
c)	Very interesting ones – POCOs, main converters, Protobuf messaging
4.4.	 Unit tests
	Wrote a number of unit tests, some for existing classes we use, others for new classes
a)	Breaking dependencies on some of the config-based classes was not possible, so tests were done by writing the configs as C# dictionaries to get to test the system. Unit tests could be run locally but this wouldn’t work with CI.
b)	Covered edge cases
c)	Following feedback, reduced the number of exceptions and tried to deal with expected failures as best as we could
	
4.5.	 Market configurations
	Dependency injection configs were a key part of 
Our approach is a carefully planned balance of tradeoffs between the safety of a strongly typed system, and the flexibility provided by querying and dependency injection. This provides an environment where:
1)	Connectivity to new markets is easy to introduce using the existing pattern of market-specific configurations for generic connectors
2)	Maintaining the underlying data structure is efficient and requires little adjustments to the current infrastructure
If a new market or a product were to be introduced in the near future, our solution provides the necessary flexibility to allow this to happen via simply adding a configuration file. If a more fundamental change is necessary, such as a mandatory piece of information to be transferred for each market, this would be added to our classes – the Protobuf-messaging would require no handler changes and the converters that use language queries (Linq) are built to work with all the data types that the Ion bus requires (string, integer, double, long, boolean, DateTime). 
– The Application architecture. 
Sticking to the responsibility chain pattern, and the same overall structure, changing the actual classes in use, and making minor changes to the dependency injection configs to adjust for our design.
– Database or storage representation and design. 
Talk about structure of IncomingRfq/OutgoingRfq here?
– A description of the design of the parts that make up the architecture

– Implementation details as necessary.
	Replacement classes
	Transformers, helpers, handlers, converters, enrichers, ensuring functionality with configs
	Unity config to wrap it all up
	Protobuf-shift
 
5.	Testing
– Describe your testing strategy (unit, functional, acceptance testing and how they are carried out). How were test cases selected? 
	Test-driven development  unit tests written prior to development
	Minimal integration testing done as of right now (24th July) as we can only modify the runtime code for the RFQ manager  messages received in RFQ manager are GenericDataRecords, which leaves little room to test our code for now.
	Integration tests should be made available soon for one of the market gateways (by 30th/31st July)
5.1.	 Unit
– Examples of specific tests and how they were carried out (e.g. using mock objects to break dependencies). Focus on the interesting cases.
NUnit is used across the technology division at the bank to create unit tests, and these are further tested in continuous integration using TeamCity. Unit tests were created for all new classes the team wrote, as well as some of the existing classes that were left unchanged, to better understand their behaviour.
With the responsibility chain pattern and the use of dependency injection, Moq was used to break dependencies and isolate individual classes and interfaces and make the testing relevant and meaningful. As examples, the IncomingRfq-class has comprehensive unit tests for all its operations, with error handling built in. The aim was full or near-full coverage to avoid having to debug the system in the integration testing phase, as this would have been far more time-consuming and tedious.
There were a few cases where Moq was insufficient for setting up test-cases as necessary information would normally be read from a configuration file, however the testing infrastructure could not achieve this. In these situations, the relevant test cases were directly added into the class temporarily, and unit tests were run to ensure correct behaviour. Once the classes had been fully tested, the placeholder configurations were removed again and classes committed to the branch. This is not an ideal solution by any means, as the test only confirms that at the time of committing the class behaves as expected. Adding further cases would require setting up the placeholder configurations again and rerunning the tests manually within the IDE and prepared for a commit again.
There were a number of converters and enrichers in the process, and the crucial ones to test were the conversions from the Ion buses weakly typed objects to our newly created strong types. Other interesting ones were enrichers, as they rely on configuration files, as well as the conversions in the RFQ manager to ensure that the business logic worked as expected.
Focusing on the incoming messages, the Ion object ‘CustomRecord’ is contains the data in list format. The market-specific configurations are used to read the relevant information from the Ion objects for the conversion process. Our initial iteration of the solution was to use reflection to populate the IncomingRfq, as this required few changes to existing code, and thus less risk of the business logic becoming flawed. However following feedback and discussion, the conversion was later done by accessing the property setters directly, and using a mapping layer to link the IncomingRfq properties to config keys, which had some variability in their names between different markets.
The outgoing messages were slightly easier to convert, as they originate from a strong type in the RFQ manager. Thus, our solution simply mapped the properties to their market-specific names as the OutgoingRfq objects were converted to the Ion object ‘RecordEntry’.

5.2.	 Integration
	Done on a DEV-server, creating RFQs from the Bloomberg Terminal (on test mode)
a)	Ion Sysadmin displays the CustomRecord chain that the Ion-platform uses (CustomRecord)
b)	Running on the DEV server, our Bloomberg Bond gateway adapter was connected to the relevant Bloomberg Gateway
c)	Required price contributions from the bank’s pricing engine
d)	Messages can be seen as CustomRecords on Sysadmin, and we could review the logs on both local gateway service and the DEV server gateway adapter 
	Took a few days initially just to set up the test environment – this involved learning more about how the Ion-bus works, opening up ports, gateways, servers, permissions and all sorts of bureaucracy to get started.
	Initially ran the existing system, to have a good overview of how everything works
	Then, started adding our code in stages
a)	Started out by converting to IncomingRfq prior to sending the messages to the RFQ Manager
b)	Shifted to Protobuf serializing
c)	Moved the IncomingRfq-conversion closer to the Ion bus
	Rough split of workload was to have Youshu focus on the RFQ Manager and myself on the gateways – to be fair, Youshu shared a big part of my workload.
5.3.	 Performance
	Performance intro
	Qualitative
	Quantitative - some stats I whipped up (XML data density, POCO object size, fairly theoretical stuff)
Considering the goal of replacing a weakly-typed data format with a strongly-typed one, there are two key aspects when assessing the quality and performance of our work. Quantitatively, the strongly-typed message and Protobuf provide a lighter solution in terms of memory requirements, message size and data enriching, writing and reading. More crucially however, the strongly typed object provides a clearer overview of the RFQ messaging process, makes the gateways easier to update, refactor and debug, as the new system is much more rigid and coherent than the legacy solution.
Quantitatively, there are aspects of the system that improved – the strongly-typed classes put less strain on system performance, as the data takes less memory, is quicker to read and write. This is particularly evident in the serializing process. First off, the 

	Performance testing – Sheng?

5.4.	 Testing Summary
– A summary of the test results and what coverage was achieved. The detailed test report(s) should appear in the appendix.
	Performance test results didn’t produce anything too groundbreaking 



6.	Conclusions

	What was achieved
a	Bulk of code
b	Testing Bloomberg bonds
c	Preparing other markets for integration testing
	What is left to do
a	Integration testing for other markets / products
b	UAT testing
c	Releasing to production
	Why we didn’t do it
a	Testing other markets is time-consuming
b	We don’t have the know-how to be efficient about this. Heavily dependent on support from the credit team to open gateways, deal with servers, connectivity etc.  essentially out of scope
c	Resources unavailable (gateways need to be unoccupied by other testing efforts etc.
	What we did to mitigate these issues
a	Prepare other markets to allow efficient integration testing when time comes
b	Coherent handover package

7.	Evaluation

	High-level evaluation
a	Strong vs weak type – advantages and disadvantages
b	Protobuf vs string serialisation
	Project-specific
a	Assess the quality of our work in terms of industry standards (ease of understanding, updating, adding new markets, debugging)
b	How well we managed the shift from config-based flexible systems to semi-hardcoded ones
	Personal (?)
a	What I learned
b	How I did
c	What to take away from this into other software projects


