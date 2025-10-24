<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Slime Mold Algorithm Implementation</title>
</head>
<body>
    <h1>Slime Mold Algorithm (SMA) Implementation</h1>
    <p>This HTML file implements the Slime Mold Algorithm in JavaScript. Open the console (F12) to see the results of the optimization on the Sphere function.</p>
    <script>
        // Sphere objective function (minimization)
        function sphere(x) {
            return x.reduce((acc, val) => acc + val * val, 0);
        }

        // Population initialization
        function initial(SMApop, dim, ub, lb) {
            let X = Array.from({length: SMApop}, () => Array.from({length: dim}, () => 0));
            for (let i = 0; i < SMApop; i++) {
                for (…
