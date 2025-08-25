# Creating Courses 

ELFRA Courses are mainly written in Markdown. But still you can embed videos and images.

The structure we need for the courses is the following: 

- Course Name
  - Topic 1
    - Content1 T1
    - Conten2 T1
  - Topic 2
    - Content1 T2
    - Conten2 T2  
.  
.  
.  



## The folder setup

As already statet the folders are structured exactly like the main structure for the courses. This means you have to have the following files and naming scheme for the example above: 

- 📂 Course-Name
  - 📑 .navigation.yml
  - 📂 1.Topic_1
    - 📑 .navigation.yml
    - 📄 1.Content1_T1.md
    - 📄 2.Conten2_T1.md
  - 📂 2.Topic_2
    - 📑 .navigation.yml
    - 📄 1.Content1_T2.md
    - 📄 2.Conten2_T2.md

The .navigation.yml files are purely for navigation, but they are important! We need to types. 

#### Type 1: "Main" .navigation.yml

Directly located in the Main folder "Course-Name"

It NEEDS the following information inside:

`title: "Course-Name"` > 🛑 This MUST be the same name as the folder its in!  
`topic: "IT"`  > These Topics have to be defined in the config.ts with the [Elfra Config Tool](https://github.com/Saftladen-Tech/Elfra-Config-Tool).
`published: "18.03.2025"`  
`type: "course"` > This can only be "course"!  

#### Type 2: "Topic" .navigation.yml

Located in the specific topic folder

It NEEDS the following information inside:

`title: "topic folder name"` > 🛑 This MUST be the same name as the folder its in!  
`description: Insert a short description of your topic here`   
`type: "chapter"` > This can only be "chapter"! 

After you have configured these files you can add as many ".md" files to your topics as you want. They can be as long as you want and can have everything inside them that a ".md" file can process. As you have seen on the example above, at the beginning of the "names" are numbers. We uses these to keep the files in the correct order! So dont forget them, if you do, your course could get scrambled up!   

Inside the base configuration of ELFRA, we provide an example course, wich you can delete after your setup! 