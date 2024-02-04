IKKE FÆRDIG!!!


I denne vejledning vil i komme til at lave en lille 3D scene, med kugler der falder ned og overholder fysikkens regler.

I vejledningen er de enkelte ting man skal gøre, opstillet som disse:

* Gør dit
* Gør dat

Øvrig tekst forklarer nærmere hvad det er vi gør, og skærm billeder er tænkt som en hjælp til at følge med.

Lad os nu komme igang!

# Start Godot

* Hent seneste version af Godot 4. *Hvis altså ikke du allerede har det.*

  **ENTEN:**

    * Hvis du har Steam på din computer, kan du installere her: [Steam - Godot Engine](https://store.steampowered.com/app/404790/Godot_Engine/)

  **ELLER:**

    * Gå til [godotengine.org/download/](https://godotengine.org/download/)
    * Brug den første download knap på siden (vi behøver ikke .NET)
    * Åben .zip filen med Godot. Den indeholder to filer.
    * Træk den største fil ud på dit skrivebord, eller et andet sted du kan finde igen.
    * Dobbelt-klik på filen for at starte Godot.
      _Godot skal ikke installeres. Dobbelt-klik på samme fil igen næste gang du vil starte Godot_

Hvis det er første gang du starter Godot får du muligvis følgende besked:

![Please Confirm...](https://github.com/marpor/codingpirates/assets/8584446/26c4c4fd-5b3d-4bf4-82d6-fc5e10ac9eca)

* Tryk **Cancel**. Vi vil lave vores eget projekt i næste skridt 😄

I denne Tutorial bruger jeg version 4.1.1. Der kan være forskelle hvis du bruger en anden version.

# Lav et nyt Godot projekt

* Tryk New Project

![New Project](https://github.com/marpor/codingpirates/assets/8584446/59e375b2-10eb-484e-846b-eb6965e14416)

* I **Create New Project** dialogen
  * Indtast et passende navn for dit projekt. For eksempel LysOgKugler
  * Hvis ikke Project Path er et godt sted til dit projekt, så vælg et andet ved at trykke på **Browse** knappen
  * Tryk **Create Folder**
  * Under **Renderer** vælg **Forward+**, med mindre du har et ældre grafikkort, så kan du prøve Mobile i stedet.

![Create New Project](https://github.com/marpor/codingpirates/assets/8584446/525ca02e-eb20-4db3-8da3-c6c173daf2b2)

Et øjeblik senere skulle du gerne være i Godot's hoved vindue, og du er klar til at gå igang med Trin 1.

# Trin 1 - Byg en scene

* Tryk **3D Scene** under Scene, Create Root Node:

![3D Scene](https://github.com/marpor/codingpirates/assets/8584446/3962c307-67f6-4641-87cf-cd70c4251e4c)

* Klik på din nye **Node3D** node for at omdøbe den
* Kald den fx "Main"
* Tryk Ctrl+S for at gemme den
* Tryk Save

Det skulle gerne se sådan her ud:

![Saved](https://github.com/marpor/codingpirates/assets/8584446/deb8589d-7c39-407f-8adc-43a296ee4bbb)

* Tryk på +'et over "Main"

![Add Child Node](https://github.com/marpor/codingpirates/assets/8584446/cfc8f25b-71ec-4f58-aedb-e844b05d79c4)

* Find CSGBox3D ved at søge efter "csgbox" - eller find den i listen under Node3D

![CSGBox](https://github.com/marpor/codingpirates/assets/8584446/b167bc94-8019-4740-98e0-0a93e14f82e2)

*CSG står for "Constructive Solid Geometry". Det er en form for 3D modellering i stil med hvad du finder i fx Blender eller Fusion 360, men meget simplere og godt til at lave lidt hurtig geometri med direkte i Godot. Hvis du er nysgerrig, kan du læse mere her: [Prototyping levels with CSG](https://docs.godotengine.org/en/stable/tutorials/3d/csg_tools.html)*

* Tryk **Create**

Tillykke, du har nu lavet din første 3D kasse i Godot! 🎉

Du skule gerne kunne se kassen både under **Scene** til venstre, visuelt i midten af skærmen, og dens forskellige egenskaber og indstillinger under **Inspector** i højre side.

![Box in Godot](https://github.com/marpor/codingpirates/assets/8584446/3bb1d48d-15a6-4b46-9323-cee27e6ad7c3)

Vi vil gerne have kassen til at være "gulv" i vores 3D scene. 


* Træk i de tre markører ![Size Manipulator](https://github.com/marpor/codingpirates/assets/8584446/14ceb241-bcdf-4bd7-87a7-0a34af539135) for at ændre størrelsen på din kasse

![Size Manipulators on Model](https://github.com/marpor/codingpirates/assets/8584446/4ccc454e-9223-4c56-8778-0995ab1e96b6)

* Gør kassen fladere, bredere og dybere, som her:

![Floor](https://github.com/marpor/codingpirates/assets/8584446/feb91c92-1a32-4246-bcb4-104f44d39ec4)

## Kamera

Før vi kan se noget i vores spil skal vi have tilføjet et kamera.

* Sørg for at **Main** er valgt under Scene (dvs. den er markeret med en anden farve).
  * Hvis den ikke er, så klik en enkelt gang på den.

![Main Selected](https://github.com/marpor/codingpirates/assets/8584446/f552b244-a546-463c-8bc3-e69b7adf22a8)

* Tryk igen på +'et over "Main" for at tilføje en ny **Node**.

Det her kommer vi til at gøre en del, da alt i Godot er bygget op på denne måde. Der er endda en genvejstast Ctrl+A (Cmd+A på Mac).

* Find **Camera3D**, enten ved at kigge under Node3D eller ved at søge efter "camera". Bemærk at alle de røde elementer er til 3D, mens de blå er til 2D.
* Tryk **Create**

Dit kamera starter med at være placeret midt i gulvet. Det er ikke super praktisk, så lad os flytte det lidt.

* Træk i den Blå og den Grønne pil for at flytte kameraet bagud og opad.

Før:

![Before](https://github.com/marpor/codingpirates/assets/8584446/af3f3495-f79b-4388-9d16-78ad3be659b1)

Efter:

![After](https://github.com/marpor/codingpirates/assets/8584446/ff5296bf-ae8d-4325-b60c-4953b14f0074)

Du kan med fordel prøve at sætte hak i ud for **Preview**, for at se hvad kameraet ser. Det burde se ud i stil med dette:

![Preview](https://github.com/marpor/codingpirates/assets/8584446/d51ea05a-382f-4f14-b39f-a8cda93810c7)








* Tilføj en Sphere (kugle)
* Tryk på 
![plus](https://user-images.githubusercontent.com/8584446/225720461-85ede35e-0d44-4a48-8e20-c0562b9c34ce.png)
ikonet under Hierarchy.  
![image](https://user-images.githubusercontent.com/8584446/225720379-3181374c-d7fc-46d9-aedb-9ef85323946a.png)

* Vælg 3D Object, Sphere.

Din nye Sphere kan nu ses både i *Hierarchy*, visuelt under *Scene*, og du kan se dens forskellige indstillinger under *Inspector* i højre side af Unity  
![Editor](https://user-images.githubusercontent.com/8584446/226473780-7619475d-90e6-424a-be73-68f7931a3ae6.png)

* Under Transform, sørg for at Position X, Y og Z står til ca. 0, 2 og 0 som her:  
![Transform Position](https://user-images.githubusercontent.com/8584446/226210975-9ac87a33-03ea-45ab-a696-482ea2560131.png)

Du kan enten taste tallene ind, eller du kan hive i de farvede pile der vises:  
![Sphere Manipulatorer](https://user-images.githubusercontent.com/8584446/226211069-00632957-b889-47be-a5c3-9fe86bdf0f9f.png)

TIP: Hvis du holder Ctrl nede mens du trækker i pilene, vil de "snappe" til "pæne" tal.

* Tilføj et Plane, som du før tilføjede en Sphere (dvs. tryk plus under Hierarchy, vælg 3D Object, Plane.)
* Sæt Position X, Y og Z til 0, -2 og 0
* Klik på "Main Camera" i Hierarchy. Du får herved et preview der gerne skulle se ud som dette:  
![Main Camera Preview](https://user-images.githubusercontent.com/8584446/226211310-45fd14e4-0540-445b-b68c-b6662c907739.png)

* Prøv at trykke Play ![Play](https://user-images.githubusercontent.com/8584446/226211356-0dcef8d8-a893-40ca-a218-86f1742a3f18.png), øverst i Unity vinduet:  
![Play Pause Menu](https://user-images.githubusercontent.com/8584446/226211343-e0ffc54d-b458-4ef8-9e4e-ea57cc027fec.png)

Du skulle gerne det samme som i preview for Main Camera, blot større!

* Tryk på Play igen for at slutte afspilningen, og komme tilbage til editering.  
  **Bemærk at hvis man hopper tilbage i Scene uden at stoppe afspilning vil ens ændringer ikke blive gemt!!**  
  Det er til gengæld en meget nem måde lige at lave små eksperimenter.

# Trin 2 - Bevægelse

Vores scene er lidt kedelig når der ikke sker noget, så lad os prøve at få kuglen til at falde ned.

* Vælg din Sphere under Hierarchy

* Vælg **Add Component** i bunden af Inspector  
![Add Component](https://user-images.githubusercontent.com/8584446/226211623-520544b5-6e3a-485e-ad37-9dd693f6e389.png)

* Vælg Rigidbody. Du kan evt begynde at taste navnet "Rigidbody" ind for at finde den hurtigere.  
![Rigidbody](https://user-images.githubusercontent.com/8584446/226211656-5e289c9b-f699-4fff-9fe6-4dd329b1eda0.png)

* Tryk Play igen, og se hvordan din Sphere falder ned på Plane med et brag... Nej, ok braget må du tænke dig til, indtil der bliver tilføjet lydeffekter 😁   
![Sphere på Plane](https://user-images.githubusercontent.com/8584446/226211785-e360b540-5c81-461d-958d-7e5f9d1c1316.png)

* Tryk Play igen for at stoppe afspilning.

# Trin 3 - Mere gang i den

Ok, det er stadig lidt kedeligt. Lad os tilføje nogle flere Spheres.

* Vælg din Sphere under Hierarchy
* Tryk Ctrl+D for at duplikere (eller højreklik, og vælg Duplicate)
* Flyt den nye Sphere lidt, så den ikke ligger præcis oven i den anden.
* Dupliker og flyt en eller flere yderligere Spheres, og prøv at placere dem så det giver en fed effekt når du afspiller.

https://user-images.githubusercontent.com/8584446/226475012-ae9b44a4-eb5c-4f77-92af-6dd085331af5.mp4

_Bemærk at duplikering af objekter på denne måde ikke er den bedste måde at lave mange ens objekter på. Her vil man i stedet normalt bruge **Prefabs**, men det vender vi tilbage til i en senere vejledning._

# Trin 4 - Sluk lyset!

Lad os prøve at gøre lyset i scenen lidt mere spændende. Som standard starter projektet med en enkelt "Directional Light" lyskilde. Den svarer lidt til hvordan lyset kommer fra solen, og belyser hele scenen jævnt fra en bestemt retning. Derudover er der lidt baggrundslys fra det Environment der er også er sat som standard.

Lad os slå begge dele fra, så vi "slukker lyset" helt.

* Vælg *Directional Light* under *Hierarchy*
* Under *Inspector*, fjern hakket til venstre for navnet.  
![Disable Light](https://user-images.githubusercontent.com/8584446/226475732-da6ab642-eec2-416b-8c4b-7c673a074c3a.png)

* Gå ind i menuen *Window, Rendering, Lighting*  
![Lighting Menu](https://user-images.githubusercontent.com/8584446/226475879-6f7ca245-b604-41d7-83e3-afa660250458.png)
* Tryk på *Environment*  
![Environment](https://user-images.githubusercontent.com/8584446/226476004-3c00e690-7b75-490f-a978-680a9cbbfbb9.png)
* Tryk på den lille cirkel med en prik 
![cirkel prik](https://user-images.githubusercontent.com/8584446/226476486-41675efa-ac4a-4e02-9edc-a29721d1eeac.png)
, til højre for *Skybox Material*  
![Skybox Material](https://user-images.githubusercontent.com/8584446/226476282-39f4a7b1-be8e-49f9-bdab-1ded8d939f33.png)
* Vælg Material "None".  
![Select Material](https://user-images.githubusercontent.com/8584446/226476386-ab86d87a-2766-48da-9a2a-f2b3c5dab50c.png)

* Sæt Environment Lighting, *Source* til *Color*
* Sæt Environment Lighting, *Ambient Color* til helt sort  
![Environment Lighting](https://user-images.githubusercontent.com/8584446/226477047-26636c2d-cf34-48fe-9b65-c82b0e8a0673.png)
* Tryk på krydset i for at lukke Lighting vinduet 
![image](https://user-images.githubusercontent.com/8584446/226477142-ef7a7d52-c41b-4775-8fb0-039364fdbeba.png)

* Klik på *Main Camera* under Hierarchy
* I Inspector, Camera, *Clear Flags* vælg *Solid Color*
* Sæt *Background Color* til helt sort  
![Camera](https://user-images.githubusercontent.com/8584446/226477367-5dac2e67-4bfd-4578-b96d-4ba9a25d4164.png)

Prøv at afspille scenen nu. Det skulle gerne være **helt sort** nat nu.

# Trin 5 - Nyt lys

* Under Hierarchy, Plus knappen, Light, vælg *Spot Light*
* Brug de farvede pile til at placere dit nye Spot light så det oplyser stedet hvor kuglerne falder ned.
* Skift til at rotere, og træk i de farvede buer for at dreje lyset. Det ser som regel bedst ud hvis lyset kommer lidt fra siden, og bag kameraet. Men prøv dig frem til noget du synes ser fedt ud!  
![Rotate Light](https://user-images.githubusercontent.com/8584446/226478172-264df3c4-047a-45ac-bfda-9e9daad32845.png)

***Tip**: Du kan bruge genvejs tasterne Q,W,E,R,T,Y til at skifte mellem de 6 forskellige værktøjer i menuen. Så tryk fx E for at skifte til Rotér, og W for at komme tilbage til flyt.*

* Øg evt *Range* og *Spot Angle* i Inspector under Light  
![Light Settings](https://user-images.githubusercontent.com/8584446/226478532-cd1c2a0a-7c49-4f5f-9eea-e53b22098356.png)

* Under Light, Shadow Type, vælg **Soft Shadows**  
![Soft Shadows](https://user-images.githubusercontent.com/8584446/226481495-0b7b540a-04cc-4f54-ae66-3176002d0d6e.png)

Du kan også justere lidt på placeringen af **Main Camera**

Kameraets **Field of View** indstilling kan bruges til at "zoome". 50 grader er som regel det der ser mest naturligt ud, men her kan en mindre Field of View godt bruges.

Fortsæt med at justere lys og kamera indtil du er tilfreds. Det kan for eksempel se sådan her ud:

![image](https://user-images.githubusercontent.com/8584446/226481739-53e4a0ab-2a62-4109-8f36-d01e892cbddd.png)

* For dit Spot Light, sæt Color til ren rød:  
![image](https://user-images.githubusercontent.com/8584446/226480639-dc64ae84-7553-4a0d-acdc-c9f8b0664fd4.png)

* Lav en kopi af dit spot light (tryk Ctrl+D)
* Flyt kopien en anelse til højre
* Ændr farven til ren grøn
* Lav en kopi mere, flyt den lidt og lav den blå

Det burde se ud i stil med dette:  
![image](https://user-images.githubusercontent.com/8584446/226481128-cda6fd2c-bcdc-4d55-88c8-691fc6f6bf97.png)

Bemærk at der hvor alle tre lys rammer, er der normalt hvidt lys.

Når du afspiller scenen får man nogle fede farvede skygger, og kuglerne skifter farve når de bevæger sig gennem de forskellige lyskilder.

Min version kom til at se sådan her ud, men jeg glæder mig til at se jeres!

https://user-images.githubusercontent.com/8584446/226482097-979f755e-363b-42c1-8d56-67c9baa1217d.mp4

Prøv gerne at tilføje flere planes, kugler og andre former!

I næste vejledning [[Lys og Kugler 2]] bygger vi videre på det vi har lavet her, og tilføjer kode så det begynder at føles lidt som et spil.