import mysql.connector
from mysql.connector import Error
from mysql.connector import errorcode
def write_file(filename, data):
    # Convert binary data to proper format and write it on Hard Disk
    with open(filename, 'wb') as file:
        file.write(data)
def readBLOB():
    print("Reading BLOB data from python_employee table")
    try:
        connection = mysql.connector.connect(host='localhost',
                             database='blob',
                             user='bot',
                             password='Groot%$#@1')
        cursor = connection.cursor(prepared=True)
        sql_fetch_blob_query = """SELECT image from images"""
        cursor.execute(sql_fetch_blob_query)
        record = cursor.fetchall()
        
        for row in record:
           
            # print("Id = ", row[0], )
            # print("Name = ", row[1])
            # image =  row[2]
            # file = row[3]
            # print("Storing employee image and bio-data on disk \n")
            write_file('/home/war/Pictures/files/f1.jpg', row[0])
            print(row[0])
            exit()
    except mysql.connector.Error as error :
        connection.rollback()
        print("Failed to read BLOB data from MySQL table {}".format(error))
    # finally:
    #     #closing database connection.
    #     if(connection.is_connected()):
    #         cursor.close()
    #         connection.close()
    #         print("MySQL connection is closed")

readBLOB()