```
Service:

User:
String reg(User user)
List<Ticket> searchTicket(String dep,String des,String time);
Transaction purchase(User user, Ticket ticket)
String cancel(Transaction tr)
List<Transaction> checkHistory(User user)
String saveCreditCard(User user,CC cc)
String removeCC(User user,CC cc)

Admin:
String add/updateTicket(Ticket ticket)
String changeTicketStatus(Ticket ticket,int status)
String changeUserStatus(User user,int status)

System:
ROLE: ROLE_USER/ROLE_ADMIN
//User login()
//logout
String email(User user, String subject, String contents)
String changeUserStatus(User user,int status)
List<Ticket> listTicket();
```