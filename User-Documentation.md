## Preparations
Configure the application with a config file, and make sure the application is up and running. To start the app, follow the instructions in [Build Documentation](https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/wiki/Build-Documentation).

## Workflow
With the intuitive UI design, getting insight into your Apache pulsar instance is easy.

<img width="1200" alt="Overview" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/ed7b0e33-ec8c-4b95-a5da-51130dd77004">

### Navbar
Navigate through the topology in Apache Pulsar effortlessly by utilizing the navbar to switch between different views.

### Filters
Efficiently filter the elements of your interest.

<img width="1200" alt="Tenant-filter-before" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/5e040d49-c5a4-40cb-afee-7080740046e3">

<img width="1200" alt="Tenant-filter-after" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/80f67b7e-f383-4e2c-941b-1dcffe6f1567">

### Drilldown
Utilize the drill-down button for seamless navigation to delve deeper into the topology level.
<br />
For example, to focus on a specific tenant, simply click on the drill-down button. This action will take you one level deeper into the Apache Pulsar instance's topology, automatically adding the selected element to the filters.

<img width="1200" alt="drill-down-tenant" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/7898f556-3bcb-482d-a8b2-42755b936a8d">
<br />

<img width="1200" alt="drill-down-name-space" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/380b7b8a-a623-430a-9ea2-31c522687958">
<br />
<br />
All elements can be filtered based on their respective topology levels, including those that are equal to or above them.
<br />
Furthermore, at the topic level, you have the ability to filter elements based on producers and subscriptions.
<br />
<img width="1200" alt="topic-filters" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/8f516732-d617-4169-b078-8d3b47b184bc">


### Show Details
Access detailed information about a specific element in the Apache Pulsar instance by utilizing the "Show Details" button.
<br />
<img width="1200" alt="show-details-button" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/26609766-938e-4761-a4b9-c583eed64aa7">

Clickable blue text provides the option to access additional information. <br />
Here clicking on the tenant or namespace links will redirect you to the higher topology levels to which this topic belongs<br />
When you click on the producer or subscriptions links, a modal will appear, displaying detailed information about them.
<br />
<img width="1440" alt="show-detailed-expanded" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/cbeb44f9-eea6-4ee8-aee1-977169d66165">

<br />

### Analyze Data streaming
In the topics view, clicking on the drill-down button will open a modal that provides detailed information about the messages associated with that specific topic. <br />

<img width="1440" alt="message-modal" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/d3133dc3-ab0a-4cbf-a835-3e9a06c79f3f">


