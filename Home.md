#pip 包管理 器
# yum install python-pip  

#pip install XXXX   安装第三方库
#coding:utf-8
import MySQLdb
conn=MySQLdb.connect(host="localhost",user="root",passwd="111111",db="mydb",port=3306,charset="utf8")
cur=conn.cursor() #得到游标对象
