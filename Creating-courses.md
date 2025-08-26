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

The .navigation.yml files are purely for navigation, but they are important! We need two types. 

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

<br>

### Adding Content

After you have configured these files you can add as many ".md" files to your topics as you want. They can be as long as you want and can have everything inside them that a ".md" file can process. 

Since we use custom styling for some elements, we suggest you use these too. Currently there are two custom styles. One for text and one for images. 

- CImage
- CParagraph

To use them, you need to wrap your content with them. Here are some examples: 

<br>
 
> **CImage**
> ```md
> ::CImage
> ![example](https://images.pexels.com/photos/546819/pexels-photo-546819.jpeg?_gl=1*1gewkzc*_ga*NjM1NjMzMDcwLjE3NTYyMDAyODA.*_ga_8JE65Q40S6*czE3NTYyMDAyODAkbzEkZzEkdDE3NTYyMDAzMDckajMzJGwwJGgw)
> ::
> ```
  
<br>
<br>
  
> **CParagraph**
> ```md
> ::CParagraph
> Ipsum eget ad est vulputate volutpat sem habitant. Tincidunt inceptos tempus facilisi tempus id facilisis nulla cursus sapien? Enim vestibulum
> morbised hendrerit gravida. Potenti eget eros dictum euismod rhoncus ultrices consectetur sociosqu? Urna velit natoque ex ad ullamcorper cras
> dictumst. Ornare ultricies tincidunt litora diam pulvinar magnis iaculis tristique sed. Purus augue lorem torquent litora accumsan curabitur quis
> lacinia. Tristique erat non ac id, rhoncus cursus. Neque vulputate dolor euismod viverra tempus mi sodales turpis. Orci montes nec habitasse,
> fermentum parturient lectus.
> ::
> ```

<br>

As you have seen on the example above, at the beginning of the "names" are numbers. We uses these to keep the files in the correct order! So dont forget them, if you do, your course could get scrambled up!   

Inside the base configuration of ELFRA, we provide an example course, wich you can delete after your setup! 