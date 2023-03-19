I denne vejledning vil i komme til at lave en lille 3D scene, med bolde der falder ned og overholder fysikkens regler.

For hvert trin i vejledningen, er de enkelte ting man skal gøre markeret tydeligt som dette:

* Giv projektet her en stjerne.  
Hvis du er logget ind på GitHub har du en knap øverst til højre der ser sådan her ud:  
![GitHub Star](https://user-images.githubusercontent.com/8584446/225725215-6daa0183-c1aa-44e9-8ed0-7e62f2ab55c3.png)  
Tryk på den 😉 

Øvrig tekst forklarer nærmere hvad det er vi gør, og de forskellige skærm billeder er tænkt som en hjælp til at følge med.

Lad os nu komme igang!

# Start Unity

* Installer Unity seneste version. Hvis altså ikke du allerede har det.
  * Gå til [unity.com/download](https://unity.com/download) og følg vejledningen der.

I denne Tutorial bruger jeg version 2022.2.11f1. Der kan være forskelle hvis du bruger en anden version.

# Lav et nyt Unity projekt

* Start Unity Hub  
![Unity Hub](https://user-images.githubusercontent.com/8584446/225712399-bbe969bd-ce4b-48c9-b0bb-3c3c9cd14056.png)

* Vælg New Project  
![New Project](https://user-images.githubusercontent.com/8584446/225712306-9d57cfd5-048a-4e9a-9404-d1dd6ee7d9f1.png)

* _Hvis du har flere versioner af Unity Editoren installeret, så sørg for at vælge den du vil bruge fra listen i toppen:_  
![Editor Version](https://user-images.githubusercontent.com/8584446/225758059-120c284d-6b2a-4753-b348-b75bc5ddda67.png)

* Vælg Core og 3D  
![Core/3D](https://user-images.githubusercontent.com/8584446/225713378-e7d6a6f9-926a-4381-bbb8-0695c05801b2.png)

* Under Project Settings, find på et godt navn til dit projekt, jeg har kaldt mit Balls2022.
* Under Location kan du trykke på mappe ikonet
![Folder](https://user-images.githubusercontent.com/8584446/225714200-170649f4-4fd4-49de-93c7-d876cbd6f502.png)
og vælge et sted på din harddisk du kan finde igen.  
![Project Settings](https://user-images.githubusercontent.com/8584446/225758416-9dd08ddc-d370-404e-81ab-9502b42a28a2.png)

* Tryk Create Project  
![Create Project](https://user-images.githubusercontent.com/8584446/225716061-736d2f45-af2c-45d0-9b3f-3d70f9ca04bf.png)

* Vent, mens Unity gør dit projekt klar. Det tager lidt tid...  
![Busy](https://user-images.githubusercontent.com/8584446/225758872-9ed70651-ada7-4682-b459-cea5c70e81d8.png)

Du skulle nu gerne være i Unity's hoved vindue, og du er klar til at gå igang med Trin 1.

# Trin 1 - Byg en scene

* Tilføj en Sphere (kugle)
* Tryk på 
![plus](https://user-images.githubusercontent.com/8584446/225720461-85ede35e-0d44-4a48-8e20-c0562b9c34ce.png)
ikonet under Hierarchy.  
![image](https://user-images.githubusercontent.com/8584446/225720379-3181374c-d7fc-46d9-aedb-9ef85323946a.png)

* Vælg 3D Object, Sphere.

Din nye sphere kan nu ses både i *Hierarchy*  
![Hierarchy](https://user-images.githubusercontent.com/8584446/225721627-a4a6d451-542e-4516-a637-159bd93094d9.png)

visuelt under *Scene*  
![Scene](https://user-images.githubusercontent.com/8584446/225721722-1e76f00e-8afa-41d8-bdc4-86dff7fbe420.png)

og du kan se dens forskellige indstillinger under *Inspector* i højre side af Unity  
![Inspector](https://user-images.githubusercontent.com/8584446/226210920-85d5ef1f-68ab-4920-a0dc-ab82dfd340ed.png)

* Under Transform, sørg for at Position X,Y,Z står til ca. 0,2,0 som her:  
![Transform Position](https://user-images.githubusercontent.com/8584446/226210975-9ac87a33-03ea-45ab-a696-482ea2560131.png)

Du kan enten taste tallene ind, eller du kan hive i de farvede pile der vises:  
![Sphere Manipulatorer](https://user-images.githubusercontent.com/8584446/226211069-00632957-b889-47be-a5c3-9fe86bdf0f9f.png)

TIP: Hvis du holder Ctrl nede mens du trækker i pilene, vil de "snappe" til "pæne" tal.

* Tilføj et Plane, som du før tilføjede en Sphere (dvs. tryk plus under Hierarchy, vælg 3D Object, Plane.
* Sæt Position X,Y,Z til 0,-2,0
* Klik på "Main Camera" i Hierarchy. Du får herved et preview gerne skulle se ud som dette:  
![Main Camera Preview](https://user-images.githubusercontent.com/8584446/226211310-45fd14e4-0540-445b-b68c-b6662c907739.png)

* Prøv at trykke Play ![Play](https://user-images.githubusercontent.com/8584446/226211356-0dcef8d8-a893-40ca-a218-86f1742a3f18.png), øverst i Unity vinduet:  
![Play Pause Menu](https://user-images.githubusercontent.com/8584446/226211343-e0ffc54d-b458-4ef8-9e4e-ea57cc027fec.png)

Du skulle gerne det samme som i preview for Main Camera, blot større!

* Tryk på Play igen for at slutte afspilningen, og komme tilbage til editering.  
  **Bemærk at hvis man hopper tilbage i Scene uden at stoppe afspilning vil ens ændringer ikke blive gemt!!**  
  Det er til gengæld en meget nem måde lige at lave små eksperimenter.

# Trin 2 - Bevægelse

Vores scene er lidt kedelig når der ikke sker noget, så lad os prøve at få bolden til at falde ned.

* Vælg din Sphere under Hierarchy

* Vælg **Add Component** i bunden af Inspector  
![Add Component](https://user-images.githubusercontent.com/8584446/226211623-520544b5-6e3a-485e-ad37-9dd693f6e389.png)

* Vælg Rigidbody. Du kan evt begynde at taste navnet "Rigidbody" ind for at finde den hurtigere.  
![Rigidbody](https://user-images.githubusercontent.com/8584446/226211656-5e289c9b-f699-4fff-9fe6-4dd329b1eda0.png)

* Tryk Play igen, og se hvordan din Sphere falder ned på Plane med et brag... Nej, ok braget må du tænke dig til, indtil der bliver tilføjet lydeffekter 😁   
![Sphere på Plane](https://user-images.githubusercontent.com/8584446/226211785-e360b540-5c81-461d-958d-7e5f9d1c1316.png)

* Tryk Play igen for at stoppe afspilning.

# Trin 3 - Mere gang i den

Ok, det er stadig lidt kedeligt. Lad os tilføje nogle flere spheres.

* Vælg din Sphere under Hierarchy
* Tryk Ctrl+D for at duplikere (eller højreklik, og vælg Duplicate)
* Flyt den nye sphere lidt, så den ikke ligger præcis oven i den anden.
* Dupliker og flyt en eller flere yderligere spheres, og prøv at placere dem så det giver en fed effekt når du afspiller.

![Flere spheres](https://user-images.githubusercontent.com/8584446/226212152-cab13bd6-d5bd-458a-8eea-ffe2ec471a8d.png)



