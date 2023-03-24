Denne vejledning bygger videre på "Balls & Lights Vejledning".

I denne vejledning laver gør vi vores scene interaktiv, så man selv kan tilføje flere kugler når man klikker med musen, og det begynder at føles lidt som et spil.

# Installer Visual Studio

I Unity koder man interaktivitet og anden opførsel med C# (udtales "see sharp"), som er et programmerings sprog Microsoft har lavet, og som bruges i alle mulige sammenhæng.

For at kunne redigere i C# koden skal vi have installeret Microsoft's Visual Studio.

* Download Visual Studio 2022 Community Edition fra https://visualstudio.microsoft.com/
* I installationen, skal du sørge for at der er hak ud for Game development with Unity  
![Game development with Unity](https://user-images.githubusercontent.com/8584446/227583926-e8ff097a-aaa1-4620-8c0f-580a5c94f00c.png)

* Hvis du vil bruge Visual Studio i mere end 30 dage, skal du logge på med en Microsoft konto.  
*Hvis du allerede har en fra Windows, Office eller Minecraft kan du bruge den.*

# Tilføj et Script

Man kan tilføje scripts til alle spil objekter i Unity, og det virker på samme måde som vi brugte "Add Component" tidligere.

Hvilket objekt man tilføjer scripts til afhænger lidt af hvad det er man vil lave, men her har jeg valgt at tilføje opførslen til vores kamera (Main Camera), da det er det eneste objekt vi har præcist ét af, og da vi i øvrigt også skal bruge kameraet til at finde ud af hvor de nye kugler skal komme fra. 

* Vælg *Main Camera* i Hierarchy
* Tryk *Add Component* i bunden af Inspector
* Vælg "New script" i bunden af listen (eller brug søge feltet til at søge efter "script")  
![Add Component, New Script](https://user-images.githubusercontent.com/8584446/227584085-d2d1874e-9b1e-4e34-8bc5-c99281c7dcf2.png)

* I Name, erstat "NewBehaviourScript" med navnet "Main"   
![Screenshot 2023-03-24 152632](https://user-images.githubusercontent.com/8584446/227584167-6e09d9d4-e73c-4b3a-928a-97e282de41ca.png)

* Tryk *Create and Edit* for at oprette det nye script
* Dobbelt-klik på *Main* ud for Script for at åbne scriptet i Visual Studio.  
 
![image](https://user-images.githubusercontent.com/8584446/227582644-12a38c50-e8bf-4530-8afd-844620bce3e5.png)

Visual Studio skulle gerne starte, og se ud i stil med dette:  
![Visual Studio 2022 Community Edition, Main.cs](https://user-images.githubusercontent.com/8584446/227584247-7cc344af-6134-415e-8bcf-3321f094463a.png)  
*Farver og opsætning kan være forskellig på din computer.*

Koden er forudfyldt med to *funktioner*: **Start** og **Update**. Teksten markeret med grøn er kommentarer, der forklarer hvad de to funktioner bruges til.

I første omgang har vi dog brug for at få fortalt koden hvilket objekt vi gerne vil lave når man klikker på skærmen. Nemlig vores kugle / sphere.

* Tilføj derfor koden til venstre for **TILFØJ DENNE**, så det står på samme måde som i udsnittet her.  
```csharp
public class Main : MonoBehaviour
{
    public Rigidbody ballPrefab;     // TILFØJ DENNE

    // Start is called before the first frame update
    void Start()
    {
```
Altså før Start(), og efter den første krøllede parantes { så det kommer til at se ud som dette:

* Gem dine ændringer. Tryk Ctrl+S (Cmd+S på Mac) for at gemme.
* Gå tilbage tilbage i Unity (Alt+Tab)

* Vælg **Main Camera** igen i Hierarchy.
* I Inspector, under **Main (Script)** skulle du nu gerne have et nyt felt **Ball Prefab** som svarer til den linje med ```ballPrefab``` vi lige tilføjede i scriptet. 

![Ball Prefab](https://user-images.githubusercontent.com/8584446/227615419-dd3305ff-72ef-4f79-8e9a-3f9b1cdd6faf.png)


Vi vil gerne have vores kode til at reagere når vi klikker på skærmen, det kan vi gøre ved at indsætte følgen


# Genbrug: Sphere "Prefab"

Når man i Unity har brug for at oprette spil objekter fra et script, bruger man oftest det der kaldes en "Prefab".

Det kommer af det engelske ord pre-fabricated, eller 

Når vi nu skal have mange bolde igang, får vi brug for at gemme 

* Gem 
