# Intro 🤔 
P48Manager is a desktop app which improves the management of P48Cierre files downloaded from ESIOS webpage. These files are XML files which show the energy production in many places. This info is shown in files with 'key-value' pairs wich describe 'hour-production' (Before 24th May 2022 hours went from 1 to 24, now each hour is divided in 4, so we can found values from 1 to 96).

P48Manager has been developed using python due to the easiness of integration in every computer in the company (Java an other options were more dificult to set up in computers... 😞). The framework used was tkinter. A library which is cross-platform and very strong for developing simply graphic user interfaces. The link for tkinter documentation is [here](https://docs.python.org/es/3/library/tk.html).

# Package Dependency Diagram 📦 
![package_dependency](https://user-images.githubusercontent.com/79643267/182563211-e1f14010-5068-4fae-8a0e-c09659286aed.png)

- **Tools container**: Classes found here are used for file processing, db managent or grapic painting. They can be replaced easily for other.
  * **Parser**: It receives the files and iterate thorugh xml tree generating data in a dictionary
  * **Painter**: Uses matplotlib in order to deploy graphics. It goes into database file in order to look for the data asked by the user.
  * **Repository**: Once the file is processed by the parser, repository can insert the data in the database system.
- **Gui**: Contains windows management code. These classes need tools, due to the fact they only have the responsability of taking care of gui components.
- **Cicles**: As we can read in the first and second line "These files are XML files which show the energy production in many places...". Here we can find these "many places". Files contain a lot of places but we only want the info of a restricted group, this group is here as an array.  

# UML Design ✏️ 
![uml_design](https://user-images.githubusercontent.com/79643267/183023253-a7139fb0-9581-4818-8446-b3b3693ce031.png)
As we know python have dynamic typing so it is not restricting. We do not need interfaces or many other things but it is always very useful a good OOP design in order to get in touch with any software.

1. What I am looking for is to show that for example adding new parsers is basically add a new classes with methods called parse, and the same for new repository classes and painters...
2. We are using a **strategy design pattern**. This pattern is known to define an algorithm family where each one is interchangeable. Also they are independent from clients that use them. MainWndow for example uses a parse but it does not know if his parse is for P48Cierre files or for any other type of files. The same happens with the painter or with the repository.
