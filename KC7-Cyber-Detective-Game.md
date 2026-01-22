Question 5: 
<img width="2560" height="984" alt="{6B0ED10C-EF15-413B-88BB-88B7FF3FB57E}" src="https://github.com/user-attachments/assets/19c00585-f707-4432-b8f2-596a82acadf1" />
This screenshot is showing the results of the specific command line that I highlighted being ran.

InboundNetworkEvents
| where timestamp between (datetime("2024-04-10T00:00:00") .. datetime("2024-04-11T00:00:00"))
| where src_ip has "18.66.52.227"
***
Question 6: 
<img width="2560" height="950" alt="{5F60D48C-E595-40FD-BB99-61AD1D87AFA5}" src="https://github.com/user-attachments/assets/3ccc754b-9c9b-4cc0-b2ff-10ce07507cbc" />
They were looking for dwake's email address
***

Question 7: 
<img width="2560" height="906" alt="{271C3448-C6F9-4B32-8F10-160047100848}" src="https://github.com/user-attachments/assets/0c4d4a97-c6d7-4864-87a1-bd9e7e192de3" />
The operator going through the info thinks dwakes music is trash
***

Question 8: 
<img width="2560" height="992" alt="{D5BFB57F-F876-497A-9227-02491B2FD6F4}" src="https://github.com/user-attachments/assets/6d0d7c26-0629-4ede-b081-22bde12426fe" />
Dwake's email address
***

Question 9: 
<img width="2554" height="948" alt="{66979D97-499E-474C-A16A-90399705A9AA}" src="https://github.com/user-attachments/assets/9561e8ee-1a8c-48a2-9acf-f4c5f15aac5f" />
Dwake gave away his security questions in his verses
***

Question 10: 
<img width="922" height="916" alt="{AF296812-216A-4CF8-AE4D-388D4323CC80}" src="https://github.com/user-attachments/assets/9aafbac8-c075-4a85-8126-b096c21f8755" />
Dwakes mothers maiden name is Washington
***


Question 11: 
<img width="917" height="915" alt="{1EFF59D7-3A79-4CDD-966F-B073B17B9FEF}" src="https://github.com/user-attachments/assets/10472ce0-1089-4a10-bc4a-0326862355fd" />
I deduced his pets name was fluffy 
***


Question 12: 
<img width="2553" height="912" alt="{48F56258-4234-4625-BF0F-82A9DB61CC62}" src="https://github.com/user-attachments/assets/84a0fd98-16c0-412f-9601-ec1910928dda" />
I found that the person who went through dwakes stuff reset his password

InboundNetworkEvents
| where timestamp between (datetime("2024-04-10T00:00:00") .. datetime("2024-04-11T00:00:00"))
| where url has_any("washington", "fluffy")
| where src_ip has "18.66.52.227"
***

Question 13: 
<img width="2537" height="946" alt="{369A2C62-1FBB-4D06-B019-87FE8CD5029C}" src="https://github.com/user-attachments/assets/af8607c7-e753-4c4f-b4cc-67b4a66f646c" />
Oh lawd

