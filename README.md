<!DOCTYPE html>
<html>
<head>
    <title>Shamir Secret Sharing</title>
</head>
<body>
    <h2>Shamir Secret Sharing Secret Calculator</h2>
    <button onclick="calculateSecret()">Compute Secret</button>
    <p id="output"></p>

    <script>
        function calculateSecret() {
            // Points (x, y) - converted to BigInt
            const points = [
                {x: 1n, y: BigInt("13444211440455345511", 6)},
                {x: 2n, y: BigInt("aed7015a346d635", 15)},
                {x: 3n, y: BigInt("6aeeb69631c227c", 15)},
                {x: 4n, y: BigInt("e1b5e05623d881f", 16)},
                {x: 5n, y: BigInt("316034514573652620673", 8)},
                {x: 6n, y: BigInt("2122212201122002221120200210011020220200", 3)},
                {x: 7n, y: BigInt("20120221122211000100210021102001201112121", 3)}
            ];

            let secret = 0n;

            for (let i = 0; i < points.length; i++) {
                let term = points[i].y;
                let num = 1n;
                let den = 1n;

                for (let j = 0; j < points.length; j++) {
                    if (i !== j) {
                        num *= -points[j].x;
                        den *= (points[i].x - points[j].x);
                    }
                }

                term = term * num / den;
                secret += term;
            }

            document.getElementById("output").textContent = "Secret (constant term) = " + secret.toString();
        }
    </script>
</body>
</html>
