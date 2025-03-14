<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Krzysztofowie Informatycy</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
        }
        h1 {
            color: #2d3e50;
        }
        p {
            font-size: 16px;
        }
        pre {
            background-color: #f4f4f4;
            padding: 10px;
            border-radius: 5px;
        }
    </style>
</head>
<body>
    <h1>Wyniki analizy pliku</h1>
    <p><strong>Liczba osób o imieniu Krzysztof:</strong> <span id="liczba_krzysztof"></span></p>
    <p><strong>Liczba informatyków:</strong> <span id="liczba_informatyków"></span></p>
    <p><strong>Liczba informatyków o imieniu Krzysztof:</strong> <span id="liczba_krzysztofowie_informatycy"></span></p>

    <h2>Pełne dane:</h2>
    <pre id="krzysztofowie_informatycy"></pre>

    <script>
        // Przykładowe dane w formacie, jakby pochodziły z pliku
        const linie = [
            "Krzysztof Kowalski 30 Informatyk",
            "Anna Nowak 25 Nauczyciel",
            "Krzysztof Wiśniewski 40 Informatyk",
            "Marek Zieliński 35 Prawnik",
            "Krzysztof Adamczyk 28 Informatyk",
            "Monika Jankowska 22 Lekarz"
        ];

        let liczba_krzysztof = 0;
        let liczba_informatyków = 0;
        let krzysztofowie_informatycy = [];

        linie.forEach(linia => {
            const dane = linia.trim().split(" ");
            if (dane.length !== 4) return;

            const [imie, nazwisko, wiek, zawod] = dane;

            if (imie === "Krzysztof") {
                liczba_krzysztof++;
            }
            if (zawod.toLowerCase() === "informatyk") {
                liczba_informatyków++;
            }
            if (imie === "Krzysztof" && zawod.toLowerCase() === "informatyk") {
                krzysztofowie_informatycy.push(linia);
            }
        });

        document.getElementById("liczba_krzysztof").innerText = liczba_krzysztof;
        document.getElementById("liczba_informatyków").innerText = liczba_informatyków;
        document.getElementById("liczba_krzysztofowie_informatycy").innerText = krzysztofowie_informatycy.length;
        document.getElementById("krzysztofowie_informatycy").innerText = krzysztofowie_informatycy.join("\n");
    </script>
</body>
</html>
