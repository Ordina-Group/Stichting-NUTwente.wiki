# Hoe kom je bij de monitoring?
1. Eerst ga je naar home in de Ordina NV directory

![image](https://user-images.githubusercontent.com/107199015/179713537-1cccd186-673e-40e3-a3e0-700b30429d02.png)

2. Daarna klik je op het gloeilampje met de text nutwente zoals hier in rood gemarkeerd
![image](https://user-images.githubusercontent.com/107199015/179713645-b8918fa8-517c-40a7-a6ad-e6ab29041ba7.png)

3. Nu kom je bij de monitoring tools je scherm zou er zo uit moeten zien
![image](https://user-images.githubusercontent.com/107199015/179713675-38f3cd4c-93c5-44c8-895f-1d66dc7b6867.png)

## Wat zijn de opties binnen Monitoring?
### Activity Log

![image](https://user-images.githubusercontent.com/107199015/179743279-9861cdef-2a74-4edc-ad0a-8944261b15cb.png)

In dit scherm worden de acties bijgehouden die worden gedaan die aanpassingen doen binnen NuTwente monitoring

### Acces control

![image](https://user-images.githubusercontent.com/107199015/179743772-bec7ce32-11cc-47d5-b7f5-3f736cd3a49e.png)

In dit scherm worden de rechten weergeven van alle rollen/ users binnen de applicatie

### Live metrics

![image](https://user-images.githubusercontent.com/107199015/179744073-3cdc294c-bc98-4638-a806-8d1101cb3fa1.png)

In dit scherm kan je live de applicatie monitoren

### Availability

![image](https://user-images.githubusercontent.com/107199015/179744328-53591f27-f4ad-4681-8109-a331844a8ab1.png)

Deze pagina is exclusief voor availability.
Op dit moment zit hier 1 test in die controleert of de site van NuTwente online is.

### Transation search

![image](https://user-images.githubusercontent.com/107199015/179744693-0967fc99-70e7-4c27-ac3f-d18bd13804e5.png)

Hier kan je een log vinden van alle transaction (denk aan: get/post/tests voor availability)

### Failures

![image](https://user-images.githubusercontent.com/107199015/179744971-0acb9514-c3b2-4fd4-8244-a96b446a7e25.png)

In dit scherm worden alle failures gelogd

### Performance

![image](https://user-images.githubusercontent.com/107199015/179745230-6ca01406-51f9-4c8b-b7a7-6ff6e58f04c0.png)

In dit scherm wordt de performance van de website bijgehouden

### Metrics

![image](https://user-images.githubusercontent.com/107199015/179745519-06361b48-5e5d-4d90-b495-d573d888a15b.png)


In dit scherm kan je metrics maken van alle eerder genoemde logging data.
Als voorbeeld heb ik hier de som van alle uitgevoerde tests omgezet in een grafiek.

### Users

![image](https://user-images.githubusercontent.com/107199015/179746093-c4b9a62c-a195-4697-a600-7f1abab8cb5d.png)

In dit scherm kan je de activiteit van users bekijken.
Deze kunnen ook worden geplot als bar/line of area chart.

Sessions en events laten meer opgedeeld de activiteiten van users zien. 

Sessions laat pakt niet unieke users maar pakt alle sessies en telt deze bij elkaar op.
Deze kunnen ook worden geplot als bar/line of area chart.

Events pakt alle acties die er gedaan zijn op de website en telt die bij elkaar op.
Deze kunnen ook worden geplot als bar/line of area chart.

# Hoe kom je bij de Logging?
1. Eerst ga je naar home in de Ordina NV directory

![image](https://user-images.githubusercontent.com/107199015/179713537-1cccd186-673e-40e3-a3e0-700b30429d02.png)

2. Daarna klik je op Log Analytics workspaces

![example3](https://user-images.githubusercontent.com/107199015/179740037-9276f17c-219d-4173-b34f-666fb13d5285.png)

3. Daarna klik je op NuTwenteAnalytics
![example4](https://user-images.githubusercontent.com/107199015/179740307-e6a66c4b-aa8d-4d9d-a0f9-201cb94c6525.png)

Nu ben je aangekomen bij logging. Er zijn echter meerdere soorten logging binnen Azure.

## Voor logging over aanpassingen gedaan door developers binnen Azure klik op äctivity log
![image](https://user-images.githubusercontent.com/107199015/179740954-c9af3fbf-bae0-4c40-9339-68a9e904a175.png)

## Voor alle logging informatie dat je kan benaderen via queries klick je op logs onder het kopje general
![image](https://user-images.githubusercontent.com/107199015/179741309-e43a4e91-467d-4f29-a144-a30f35aa6621.png)

Vanuit de Nutwente Resource Group kan je ook bij deze pagina's komen, zowel de logging als het monitoren. Het is echter aangeraden als je het voor de eerste keer doet om de routes te volgen in deze wiki pagina.