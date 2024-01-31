What to do if you cannot get the editor to work. If the game you are making does not work, that is a whole different thing!

If you get an error like this when installing Django, try installing with administrator rights

> ERROR: Could not install packages due to an OSError: [WinError 2] The system cannot find the file specified: 'C:\\Python312\\Scripts\\sqlformat.exe' -> 'C:\\Python312\\Scripts\\sqlformat.exe.deleteme'

If you see this, there is a problem with Django; try re-installing.

> Traceback (most recent call last):
>   File "C:\Users\ak_jo\OneDrive\Documents\GitHub\QEditor\manage.py", line 11, in main
>     from django.core.management import execute_from_command_line
> ModuleNotFoundError: No module named 'django'
