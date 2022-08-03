# Intro 🤔 
P48Manager is a desktop app which improves the management of P48Cierre files downloaded from ESIOS webpage. These files are XML files which show the energy production in many places. This info is shown in files with 'key-value' pairs wich describe 'hour-production' (Before 24th May 2022 hours went from 1 to 24, now each hour is divided in 4, so we can found values from 1 to 96).

P48Manager has been developed using python due to the easiness of integration in every computer (Java an other options were mor dificult... 😞). The framework used was tkinter library which is cross-platform and very strong while developing simply graphic user interfaces.

# Package Dependency Diagram
![package_dependency](https://user-images.githubusercontent.com/79643267/182563211-e1f14010-5068-4fae-8a0e-c09659286aed.png)

- **Tools container**: Classes found here are used for file processing, db managent or grapic painting. They can be replaced easily for other.
  * **Parser**: It receives the files and iterate thorugh xml tree generating data in a dictionary
  * **Painter**: Uses matplotlib in order to deploy graphics. It goes into database file in order to look for the data asked by the user.
  * **Repository**: Once the file is processed by the parser, repository can insert the data in the database system.
- **Gui**: Contains windows management code. These classes need tools, due to they only have the responsability of taking care of gui components.
- **Cicles**: As we can read in the first and second line "These files are XML files which show the energy production in many places...". Here we can find these "many places". Files contain a lot of places but we only want the info of a restricted group, group is here as an array.  

# UML Design
As we know python python have dynamic typing so it is not restricting. We do not need interfaces or many other things but it is always very useful a good OOP design in order to get in touch with the software.
![uml_design](https://user-images.githubusercontent.com/79643267/182583233-34214b9c-3a9a-47a6-817c-8e1da9fd8442.png)


