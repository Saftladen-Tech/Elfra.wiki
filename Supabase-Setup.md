# Configure and Prepare Supabase

> ⚠️ IMPORTANT
> These settings should be done by a professional. Please ask your local administrator for help!

## 1. Register

First of all, you have to register yourself and createn an Account. 

https://supabase.com/

## 2. Create an Organization

Now you can create your organization and select a plan. Inside this organization you can then configure the project. 

## 3. Create the project

Inside the organization you then create the "ELFRA" - Project. Inside the project you create the needed databases!  

## 4. Setting up the project
To use the project you need to setup 2 main databases. Luckily, the authentication database is primarily set up and just needs configuration. We also need one additional table. So lets create that first

## Create table

To create a new table, you click on "Database" in the lefthand sidebar. Inside the "Database" tab, you the multiple settings. For now we just want to create a table. So click on "Tables". Here click on the green "New table" button.

Create this table: 

**Name:** _progress_tracking_
**Enable Row Level Security (RLS):** ✅  
**Enable Realtime:** ✅  

Columns:  
| Name | Type | Default Value | Primary | Settings |
| ---- | ---- | ------------- | ------- | -------- |
| id | int8 | - | ✅ | Inside the settings, check "Is Identity" |
| user_id | uuid | NULL | | |
| course_name | text | NULL | | |
| course_position | int4 | 0 | | |
| course_length | int 4 | 0 | | | 
| created_at | timestamp with time zone | now() | | |

Foreign keys:  
To correlate the users, you have to setup the user_id as foreign key. Select "add foreign key relation"

**Select a schema:** _auth_
**Select a table to reference to:** _users_

**Select columns from auth.users to reference to:** user_id -> id

**Action if referenced row is updated:** _Cascade_
**Action if referenced row is removed:** _Cascade_

Thats all you have to do in here for now. Surely you can configure more stuff to your liking, but thats all that we need for elfra.

## Configure project

Inside your project on the left side, you would have a sidebar. Inside the Sidebar you select "authentication". Inside the "authentication" tap you can configure multiple settings. For now we just need to configure the following:

- Policies
- SignIn Providers
- URL configuration 

You propably want to change the eMails and other fields to. Please cnosult the official [documentation](https://supabase.com/docs)

### Policies

Inside the policies you have to configure, who can access what. This limits the users to only see their own data and also collect informations from the tables. Click on "Create policy" to create.

#### Policy 1: Enable insert for authenticated users only

**Policy Name:** _Enable insert for authenticated users only_
**Table:** _public.progress_tracking_
**Policy Behavior:** _Permissive_
**Policy Command:** _INSERT_
**Target Roles:** _authenticated_

Code:  
```sql
alter policy "Enable insert for authenticated users only"
on "public"."progress_tracking"
to authenticated
with check ( true );
```

### Policy 2: Enable users to view their own data only

**Policy Name:** _Enable users to view their own data only_
**Table:** _public.progress_tracking_
**Policy Behavior:** _Permissive_
**Policy Command:** _SELECT_
**Target Roles:** _authenticated_

Code:  
```sql
alter policy "Enable users to view their own data only"
on "public"."progress_tracking"
to authenticated
using ( (( SELECT auth.uid() AS uid) = user_id) );
```

### Policy 3: Users can update their own progress

**Policy Name:** _Users can update their own progress_
**Table:** _public.progress_tracking_
**Policy Behavior:** _Permissive_
**Policy Command:** _UPDATE_
**Target Roles:** _authenticated_

Code:  
```sql
alter policy "Users can update their own progress"
on "public"."progress_tracking"
to authenticated
using( (user_id = auth.uid()) with check ((user_id = auth.uid()));
```

### SignIN Providers

Inside the signin providers you have to select the providers that you want. Please follow the [official documentation](https://supabase.com/docs) on how to configure these! 

### URL configuration

To use the correct redirects in the production page, you need to configure your URLs. 

Your Site URL and also your Redirect URLs should be the address of your planned website. 

e.g.: _https://wwww.thisismyelfrapage.com_

## 5. Getting the needed secrets

Now, to connect your supabase project to your ELFRA instance, you need to get 2 values out of your project.  

- SUPABASE_URL
- SUPABASE_KEY

To get the supabase url, you need to go to your project settings inside supabase. Inside you want to click on "data api". There you need to copy the "Project URL" and paste it into your .env file with the variable name "SUPABASE_URL" (You can use the '.env.example' as baseline for your '.env').

Secondly, you need the "anon public key". To get this one, we need to stay inside the project settings, but select "API Keys". Inside, there is a section called "Legacy API keys". There you want to copy the "anon public" - Key and paste it into the "SUPABASE_KEY" inside your .env file.

### Now you are all set and can start configuring and setting up your ELFRA!