| CW | Team 1        | Team 2  | Team 3 |
|:--:|:--------------|:--------|:-------|
| 42 | All: Group Formation, Task Distribution |
| 43 | All: Risk Report, SWOT Analysis, Proof of working development environment|
| 44 |     |      |     |
| 45 |     |      |     |
| 46 |     |      |     |
| 47 |     |      |     |
| 48 |     |      |     |
| 49 |     |      |     |
| 50 |     |      |     |
| 51 - 1 | Christmas Vacation Time |
| 2 | All: Code Freeze |
| 3 |     |      |     |
| 4 | All: Final Presentation, Submission of Proress Report |

Below is the list of all the tasks planned for IDA in WS18/19 along with their respective task descriptions:

### 1. IDA-NLE (Natural Language Engine): 
1. Will use dependency graphs to identify the context and extract information from the conversation.
2. Upon identifying the topic, it will initiate a conversation thread for that topic using the description provided by the developer.
#### Task Description:
Coming up with an implementation of natural language engine that facilitates developers to describe a criteria to receive invocation from the engine.
The description will define the flow of the conversation thread for the engine and will be passed on any defined parameters to its associated method. 

For Example: For the bar-graph functionality the developer needs to create a document which describes how should the IDA interact with the user over this converstation. The engine on the other hand should use the document provided by developer to post follow up questions like "What should be the x-axis?" (Which will be mentioned in the document). The engine will create a conversation thread in its memory and will make sure to follow up with the user for the continuation or termination of the thread.

In our first engine model we will only allow user to go through the conversations sequentially. Later, we could work on more complex models where user can switch back and forth between the topics.

The document should have prospects of providing description for Help/Hint to user.

### 2. User Workspace Persistence:
1. Admin portal for User CRUD operations
2. User logon handling
3. User activity and workspace persistence
4. User data list screen

#### Task Description:
A user will be able to save their current progress and log back on to the same screen. Also, the custom defined/generated tables using filtering/clustering/joins will be stored and tagged to the individual user for future reference. 
User will be allowed to manage their data on a separate screen.

### 3. Storyboard Creation:
Storyboard feature for the user to generate a storyboard based on the operations performed in the current workspace. A stoyboard will provide user a separate url that they can share with others as a report/result of their data analysis

### 4. Visualizations as plugin:
Coming up with a description format for visualizations that can be directly plugged into IDA with help of a generic visualization framework.

### 5. Uniform Dataset Format:
Choosing uniform dataset format that can provide ease of performing operations such as (joins/filter/sort/elastic search etc).
Also, implementation of adapters that can convert csv, xml and sql data into the choosen format.

### 6. Testing: 
1. JUnit Test cases for backend code
2. Test cases for UI Based code
3. Manual Testing as an end user

### 7. Speech to Text Conversion:
Implementation of API to provide speech to text input for IDA

### 8. Deployment Automation:
Automating the deployment of IDA's required resources onto the remote machine. (Jenkins can be used)

### 9. UI Beautification:
Designing a better and more responsive UI + fixing the existing UI shortcomings/bugs.

### 10. DataDumps as plugin:
1. Better scraping of scikit documentation
2. Designing uniform format for datadump in order to enable IDA to understand and call any library on python and java. (for now)

### 11. Logs Creation:
1. Using Spring AoP to provide universal logging of all the exceptions and method calls.

### 12. Wiki Creation:
1. Wiki for end users to understand how to utilise IDA efficiently
2. Wiki for developers to allow them to know "how to"s of IDA

