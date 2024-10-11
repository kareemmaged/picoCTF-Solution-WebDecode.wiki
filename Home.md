# picoCTF-Solution-WebDecode
## Question: Do you know how to use the web inspector?

👉 After launching the instance we will get this Website 

![2](https://github.com/user-attachments/assets/03ef7946-6303-4e7c-9079-8d1113b8a60b)

1️⃣ Click on **About** in the Navigation tabs

2️⃣ Then view the page's source code 👇
 
![3](https://github.com/user-attachments/assets/b612e33d-f1aa-4e19-87a6-236c13030b42)

3️⃣ You will find a string that looks encoded 👇

![6](https://github.com/user-attachments/assets/d44ccab1-162c-49d2-86b8-fbaaf82bd332)

**The string looks like a base64 **

4️⃣ Copy this string and go to [Base64 Decoder ](https://www.base64decode.org/) to decode it

### BINGO we found the flag


![5](https://github.com/user-attachments/assets/477b9f34-4267-49cc-8412-268f2bfc58ce)
