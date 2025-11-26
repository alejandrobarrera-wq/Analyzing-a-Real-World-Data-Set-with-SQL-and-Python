# Analyzing-a-Real-World-Data-Set-with-SQL-and-Python
#you will practice analyzing a real-world data set using an SQLite database with Python

!pip install pandas 
!pip install ipython-sql
!pip install seaborn
import seaborn as sns
%load_ext sql
#Install the 'ipython-sql' and 'prettytable' libraries using pip
!pip install ipython-sql prettytable

import csv, sqlite3
con = sqlite3.connect("socioeconomic.db")
cur = con.cursor()
%sql sqlite:///socioeconomic.db

# Import the 'prettytable' library, which is used to display data in a formatted table
import prettytable
# Set the default display format for prettytable to 'DEFAULT' (i.e., a simple table format)
prettytable.DEFAULT = 'DEFAULT'

%sql SELECT * FROM chicago_socioeconomic_data limit 5;

%sql SELECT COUNT(*) FROM chicago_socioeconomic_data;

%sql SELECT COUNT(*) FROM chicago_socioeconomic_data WHERE hardship_index > 50.0;

%sql SELECT MAX(hardship_index) FROM chicago_socioeconomic_data;

#We can use the result of the last query to as an input to this query:
%sql SELECT community_area_name FROM chicago_socioeconomic_data where hardship_index=98.0;

#or another option:
%sql SELECT community_area_name FROM chicago_socioeconomic_data ORDER BY hardship_index DESC LIMIT 1;

#or you can use a sub-query to determine the max hardship index:
%sql select community_area_name from chicago_socioeconomic_data where hardship_index = ( select max(hardship_index) from chicago_socioeconomic_data );

%sql SELECT community_area_name FROM chicago_socioeconomic_data WHERE per_capita_income_ > 60000;

# if the import command gives ModuleNotFoundError: No module named 'seaborn'
# then uncomment the following line i.e. delete the # to install the seaborn package 
# !pip install seaborn

!pip install matplotlib seaborn
income_vs_hardship = %sql SELECT per_capita_income_, hardship_index FROM chicago_socioeconomic_data;
plot = sns.jointplot(x='per_capita_income_',y='hardship_index', data=income_vs_hardship.DataFrame())

