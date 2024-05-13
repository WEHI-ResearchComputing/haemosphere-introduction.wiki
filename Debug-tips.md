# Setup development environment
If Team is not familiar with the VI or server code editing, VScode gives you good IDE environment. Using SFTP connection helps server coding more easily compare to direct modifying on server.

[VScode setup] (https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Haemosphere%20Introduction/Technical%20Notes%20Semester%201%202024/04_SSH%20Remote%20Instructions.docx?d=w77f9c5e3ef9848a4add46930411b101c&csf=1&web=1&e=kFa7Bs) manual will help you to setup VScode remote development environment.

# How to show server logs

If you have configured and launched the server by following the environment setup manual, the server logs will be created under the /haemosphere directory. The shell program responsible for starting the server is run.sh, and you can verify that it generates log files named based on the start date of the server, such as /haemosphere/nohup_2024-04-15_00-24-36.log. Programmers can check the status of the program and refer to this file for debugging based on the information generated.

# How to add server output to the logs

[Check this document](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/Haemosphere%20Introduction/Technical%20Notes%20Semester%201%202024/Add%20server%20log%20to%20py.docx?d=w2ebf2feac97b4132a2ca27d72d6c2b4d&csf=1&web=1&e=dBFggq)