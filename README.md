# tsikkel-ja-massiiv
```
{


    {
        // -- 1: küsime nime ja parooli
        string correctName = "Danila";
        string correctPassword = "12345";

        Console.Write("Sisesta oma nimi: ");
        string userName = Console.ReadLine();

        // kontrollime, kas nimi on õige
        if (userName != correctName)
        {
            Console.WriteLine($"Isik {userName} ei ole registreeritud!");
            return;
        }

        Console.Write("Sisesta oma parool:");
        string userPassword = Console.ReadLine();

        // kontrollime, kas parool on õige
        if (userPassword != correctPassword)
        {
            Console.WriteLine($"Vale parool, {userName}!");
            return;
        }

        // -- 2: mõlemad õiged ---
        Console.WriteLine($"Tere tulemast, {userName}!");

        // loome massiivi suurusega 3
        string[] pets = new string[3];
        int count = 0;

        // -- 3: while-tsükkel lemmikloomade jaoks 
        while (count < pets.Length)
        {
            Console.Write($"Sisesta lemmiklooma nimi {count + 1}: ");
            string pet = Console.ReadLine();

            if (string.IsNullOrWhiteSpace(pet))
            {
                Console.WriteLine("Nimi ei tohi olla tühi!");
                continue;
            }
            pets[count] = pet;
            count++;
        }

        // -- 4: näitame mitu nime sisestati 
        Console.WriteLine($"Sa sisestasid {count} lemmiklooma nime.");

        // kuvame kõik sisestatud nimed
        Console.WriteLine("Sinu lemmikloomad on:");
        for (int i = 0; i < pets.Length; i++)
        {
            Console.WriteLine($"{i + 1}. {pets[i]}");
        }

        // -- 5: küsime, milline on lemmikloom
        Console.WriteLine("Milline neist on su kõige lemmikum? (sisesta number 1-3):");
        string valik = Console.ReadLine();
        int index = int.Parse(valik); 
        string favorite = pets[index];
        index = index + 1;

        // kuvame tulemuse
        Console.WriteLine(userName + ", sinu kõige lemmikloom on " + favorite);
    }
}
