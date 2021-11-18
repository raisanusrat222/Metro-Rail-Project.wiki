A coding standard makes sure that all the developers working on the project are following certain specified guidelines. The code can be easily understood and proper consistency is maintained.: The purpose of having a coding standard is to improve readability, reusability, maintainability, reduce the complexity of the code, and so on.

Naming Conventions:
-------------------
Variables Name:
---------------
* Local variable name should be in lower case and for multiple words variable should be in (snake_case). 
 Example: name, id, ticket_no
* Global variable should use PascalCase.
Example: GlobalScope
*  Boolean type variable can start with “is/has/have”. (if it’s not necessary then you can use a general naming convention). 
Example : is_employee=True
*  It is better to avoid the use of digits in variable names.

Constant Name:
--------------
Constants are usually defined on a module level and written in all capital letters with underscores separating words to enhance readability. Examples include MAX_OVERFLOW and TOTAL.
Function Name: We should use lowercase words or separate words by the underscore.Example : myfunction, my_function

Method Name:
-----------
Methods should be verbs or verb phrases and use Camel casing. Example: toString(), getName().

Class Name:
-----------
Class Names should be in Pascal Casing. Example: MyPage. Note that there is a separate convention for builtin names: most builtin names are single words (or two words run together)

Package and Module Names:
-------------------------
Package and module names should be in lower case and short. The use of underscores is discouraged.

Exception Names:
----------------
 Exceptions should be classes, the class naming convention applies here. However, you should use the suffix "Error" on your exception names (if the exception actually is an error).