### Challenge 1 File Upload XSS
- I uploaded the HTML file and tried opening it. I was shown this popup below.
<img width="459" height="170" alt="{B4DA1940-D7CC-4DB7-BD78-AB9101BD6119}" src="https://github.com/user-attachments/assets/98c1f6c2-311c-4c58-b0c2-32d80739909a" />

***

### Challenge 2 Reflected XSS
- I copy and pasted the exploit URL into google and was show the popup below.
<img width="1275" height="279" alt="{71D158AE-7D61-4C34-B8FD-AA364A56540D}" src="https://github.com/user-attachments/assets/a211e119-e80a-4052-b276-828bd68a00df" />

***

### Challenge 3 Stored XSS
- I pasted the exploit into a new snippet and it showed me a pop up when I hovered over "read this!"
<img width="1269" height="398" alt="{87144813-5100-47D8-86B1-FB9D5FCFC555}" src="https://github.com/user-attachments/assets/3f49bbf3-33d4-407d-a77e-11f1f5c9a44a" />

***

### Challenge 4 Stored XSS via AJAX
- I injected an XSS payload into my Gruyere snippet field that exploits a bug in the AJAX code, causing an alert to trigger when the refresh link is clicked.
<img width="850" height="214" alt="{EEB5F0F1-13F5-4E2A-820F-3DB1101B045A}" src="https://github.com/user-attachments/assets/304ea8df-f4c8-4a6d-ae6e-5f4d5f6683d8" />

***

### Challenge 5 Reflected XSS via AJAX
- I crafted a malicious URL that, when clicked, executes an alert via Gruyere's AJAX feed because the server returns .gtl files as text/html, allowing the browser to execute the embedded script.
<img width="1273" height="232" alt="{3FFBE7F7-60C0-4C1E-9F36-B18AE308B50E}" src="https://github.com/user-attachments/assets/446d68e6-c4cb-4aab-bce5-7367f7b0ea58" />

***

### Challenge 6 DoS Overloading the Server
- I performed a DoS attack on Gruyere by uploading a self-referencing menubar.gtl file containing a recursive include loop to the resources directory via a path traversal exploit, causing the server to overload when it processes the request.
<img width="1272" height="1029" alt="{780307A4-045D-4A50-84BA-7FBBD20CD15A}" src="https://github.com/user-attachments/assets/e9e57aa6-5a9e-4a4e-987e-42824d98f940" />


***

### Challenge 7 DoS Quit the Server
<img width="533" height="88" alt="{41FADB6C-10BB-4C45-8E07-38FBDAF4D0D1}" src="https://github.com/user-attachments/assets/eb9779d4-1597-47a6-9112-b17816acb1f9" />
- The screenshot I took showed I have two admin tabs on this acount
- By putting the link shown below, I stopped the server with no admin privledges
<img width="1271" height="318" alt="{92FF5644-84B8-41D4-B672-F7225F8F1690}" src="https://github.com/user-attachments/assets/b460402d-69f6-48f0-bf54-de80b3672568" />


***
## Challenge 8 File Upload XSS
- I uploaded the HTML file and tried opening it. I was shown this popup below.
<img width="459" height="170" alt="{B4DA1940-D7CC-4DB7-BD78-AB9101BD6119}" src="https://github.com/user-attachments/assets/98c1f6c2-311c-4c58-b0c2-32d80739909a" />

***

### Challenge 9 Reflected XSS
- I copy and pasted the exploit URL into google and was show the popup below.
<img width="1275" height="279" alt="{71D158AE-7D61-4C34-B8FD-AA364A56540D}" src="https://github.com/user-attachments/assets/a211e119-e80a-4052-b276-828bd68a00df" />

***

### Challenge 10 Stored XSS
- I pasted the exploit into a new snippet and it showed me a pop up when I hovered over "read this!"
<img width="1269" height="398" alt="{87144813-5100-47D8-86B1-FB9D5FCFC555}" src="https://github.com/user-attachments/assets/3f49bbf3-33d4-407d-a77e-11f1f5c9a44a" />




