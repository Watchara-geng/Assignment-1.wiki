1. ติดตั้ง Java Version 11
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/1.JPG)

2. จะขึ้นหน้าโหลด 
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/2.JPG)

3. ติดตั้ง Java สำเร็จ 
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/3.JPG)

4. ติดตั้ง Jenkins โดยสามารถโหลดได้จาก  https://www.jenkins.io/download/
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/4.JPG)

5. ทำการเลือก Path ที่ต้องการติดตั้ง
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/5.JPG)

6. เลือกอันที่ 1                          
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/6.JPG)

7. ทำเลือก port และ Test ในที่ใช้ port 8080
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/7.JPG)

8. ทำเลือก path java ที่ได้ติดตั้งไปใน ขั้นตอนที่ 1
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/8.JPG)

9. กด next       
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/9.JPG)

10. รอติดตั้ง               
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/10.JPG)

11. จะขึ้นต่างแบบนี้เมื่อทำการติดตั้งเสร็จ 
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/12.JPG)

12. หา password จาก ไฟล์ที่ติดตั้งมา
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/11.JPG)

13. จะขึ้นหน้าต่าง จากนั้นให้เลือก Install suggested plugins
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/13.JPG)

14. รอติดตั้ง                                                
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/14.JPG)

15. สร้าง account                                                            
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/15.JPG)

16. สร้าง account สำเร็จสามารถเริ่มใช้งานได้                                                  
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/16.JPG)

17. เลือก New item เพื่อเริ่มใช้งาน
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/17.JPG)

18. ตั้งชื่อได้ตามต้องการ จากนั้นเลือก Freestyle project
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/18.JPG)

19. จะแสดงหน้าต่างดังนี้
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/19.JPG)

20. เลือก Source Code Mangement
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/20.JPG)

21. เลือก Git               
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/21.JPG)

22. วางลิ้ง Github สำหรับการ pull code
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/22.JPG)

23. pull code สำเร็จ            
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/23.JPG)

24. เช็คไฟล์ที่ทำการ pull มาได้จาก Workspace 
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/24.JPG)

25. ทำการเลือก pipeline สำหรับ การ Compile Code ต่างๆ
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/25.JPG)

26.  Compile code ที่เขียนด้วยภาษาต่างๆ ในที่นี้เขียนด้วย python
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/26.JPG)

27.  แสดง code ที่ได้เขียนไป
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/27.JPG)

28. หากมี file python code ก็สามารถสั่งรันได้โดย
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/33.JPG)

29. ผลลัพธ์จากการ run python file
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/32.JPG)

30. การใช้งาน Robot framework จะต้องติดตั้ง Robot Framework plugin ก่อน โดยไปที่ Manage Jenkins ---> Manage Plugins ทำการค้นหาว่าได้ติดตั้งแล้วหรือยัง ถ้าติดตั้งแล้วใน
Installed  จะแสดงดังภาพ แต่ถ้ายังจะต้องไปติดตั้งใน Available
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/34.JPG)

31. ทดลองใช้งาน Robot framework โดยดึงไฟล์ ทดสอบจาก git hub
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/30.jpg)

32. ผลลัพธ์ 
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/28.jpg)
              
![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/31.jpg)

![](https://github.com/Watchara-geng/Assignment-1/blob/main/image_jenkins/29.jpg)


***เนื่องจากเครื่องของผมมีปัญหาในการทดสอบคือไม่สามารถรันไฟล์ Robot ใน jenkins ได้ ผมจึงได้ยืมเครื่องของเพื่อนในการทดสอบ Robot Framework ครับ******

