The Content Management System: Force, or CMSForce, is a system that allows users to store URL links and Metadata concerning pieces of code or documents relating to one or more subjects. Users can enter subjects, such as "Java", "HTML", etc., as well as Content information: a Title, Description, and Format of the content, with a URL of where it is located.

***

## Architecture

The project is designed with scalability and modularity in mind. Features are broken up into multiple discrete Angular units: Endpoint & URI Constants, Local Persisted Data Storage, Web Service Communication, and Pages & Navigation.



### Endpoint & URI Constants

- #### Endpoints Service

        A service that provides Base URL of Web Service in addition to URI mappings for sending REST requests.



### Local Persisted Data Storage

- #### Module Store

        A service that provides ability to retrieve all Modules from database while simultaneously retrieving, sorting, and storing data about each Module. This allows components to quickly retrieve whatever Module or Module metadata they need without sending further requests, e.g. Module names.



### Web Service Communication

- #### Module Fetcher

        A service that provides the ability to create or retrieve modules from backend web service.

- #### Content Fetcher

        A service that provides the ability to create or retrieve content from backend web service.



### Pages & Navigation

- #### Content Creator

        A component that allows users to create new content using multiple inputs.

- #### Content Finder

        A component that allows users to retrieve a list of content filtered by user inputs.

- #### Module Creator

        A component that allows users to send new subjects to the backend web service.

- #### Module Index

        A component that provides an expandable list of all modules and their content.

- #### Navigation Bar

        A component that allows user to quickly navigate to any component.
