# Welcome to the Elfra wiki!

> In this wiki, you'll find all of the related documentation of features and sections for getting started and configuring the framework for your needs!


> #### ⚠️ IMPORTANT ⚠️
>
> Make sure you have [supabase setup](https://github.com/Saftladen-Tech/Elfra/wiki/Supabase-Setup) and created a ".env" file with the necessary environment variables. (The file needs to be created in the root directory)
> _You can use the ".env.example" file as a reference/base._

---

We recommed to download the latest stable release and not use the main branch for your install!

---

<h2> 1. Basic Informations </h2>

In the Elfra Config Tool, you can select the desired color schemes, fonts, and font providers, courses for the topic overview, and whether user management should be used. See here Elfra Wiki (Supabase required). Here you can select which provider should be used.
 
Organizational information such as website and name can also be entered here.
 
After completing the configuration and confirming with “Generate configuration,” the config.ts file is saved and then copied into the ELFRA project.
 
The color selection defines the design and can be changed as desired using RGB code, HEX code, or HSL code.
 
The course names can be created here for the overview on the main page. You can also choose from the predefined colors here.

<details>
<summary><h2> 2. Getting Started & Configure</h2></summary>

Now since you have everything setup, you can start to configure your application and add courses. For now, courses have to be created manually. Down the road this should be done with the [Elfra Config Tool](https://github.com/Saftladen-Tech/Elfra-Config-Tool). 

If you want to know how to create a course [click here](https://github.com/Saftladen-Tech/Elfra/wiki/Creating-courses)

### Configure



#### elfra_config

This folder is generated in your Home directory (~/elfra/config) on first start of the container.
This folder is home to your config.ts file which is being created and edited by the [Elfra Config Tool](https://github.com/Saftladen-Tech/Elfra-Config-Tool)

</details>

### FAQ

<details>
<summary>How do I add courses ?</summary>
To add courses, you can just create one following the steps [here](https://github.com/Saftladen-Tech/Elfra/wiki/Creating-courses). After you have created on, you need to add it to the "elfra_course" volume inside docker!
</details>
<details>
<summary>How to Style the framework ?</summary>
If you want to style ELFRA please use the [Elfra Config Tool](https://github.com/Saftladen-Tech/Elfra-Config-Tool) to create the configfile with the styling you want!
</details>