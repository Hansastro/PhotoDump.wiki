from datetime import datetime

# Convert the date and time from Exif format to string
date = b'2018:07:29 15:16:37'.decode("utf-8") 

# Createa an datetime object.
datetime_object = datetime.strptime(date, '%Y:%m:%d %H:%M:%S')

# Extract only the year with two digits and the month.
datetime_object.strftime('%y%m')

