So I did open the solution direct from Visual Studio 2019 then ... It works
Problem the connection Strings in : 

**ASP-NET-Online-Survey-master\Survey-online.Web\Web.config**

I tryed to changed the existant by this : 

<add name="LocalSqlServer" **connectionString**="Data Source=**localhost**;Initial Catalog=|DataDirectory|ASPNETDB.MDF;Integrated Security=true;User Instance=True" providerName="System.Data.SqlClient"/>

< add name="QuestionnaireDB" connectionString="Data Source=localhost;Initial Catalog=|DataDirectory|Questionnaire.mdf;Integrated Security=true;User Instance=True" providerName="System.Data.SqlClient"/> 


But this is the message I get returned by the application : 

                                          Message from the application
    The user instance login flag is not supported on this version of SQL Server. The connection will be closed.

This is really a mess the fu***** SQL Server and all his versions ... SQL Local / Local DB / SQL Express / SQL Express Local DB / SQL Server / SQL f*** the daube came to be incompatible with my code.

GGGrrrrrrr !!!!!!!

I should make a migration from SQL Express version x.xx fu***** to SQL Server Express 2018 version 2019 VS Community.

![Survey Online](https://drive.google.com/file/d/1KORhgvFIBrAm5_QkZfzA0kJfVN_DfE-5/view?usp=sharing)

If someone has any solve? Feel free to tell me !

## Solution

This is mutch more simple explaination is here :

LocalDB instances are all "User Instances", and there's no need to specify **User Instance=true** in your connection string, in fact it is not even supported (as you can see). Just remove this part and it's going to work fine.
