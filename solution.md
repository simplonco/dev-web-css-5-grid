---
title: "CSS 5 : Grid - Solution"
show_toc: false
parent: "CSS 5 : Grid"
---

Consulte les onglets `index.html` et `style.css` ci-dessous pour voir la solution qui t'est proposée.
Tu peux aussi ouvrir le code avec CodeSandbox pour plus de lisibilité.

{% capture my_html %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Display Grid | Exercise</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <main>
        <section>
            <article>
                <h2>Title 1</h2>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit.</p>
            </article>
            <article>
                <h2>Title 2</h2>
                <p>Nulla sint dolor non repellendus veniam nemo voluptatibus voluptas maxime nam animi</p>
            </article>
            <article>
                <h2>Title 3</h2>
                <p>Hic tempore, debitis quisquam, molestias quas vel corporis magnam fuga.</p>
            </article>
        </section>
    </main>
</body>
</html>
{% endcapture %}

{% capture my_css %}
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    line-height: 1.5;
    background-color: grey;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
}

main {
    max-width: 80ch;
    margin: 0 auto;
    padding: 1rem;
    background-color: white;
}

section {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 1rem;
}

article {
    padding: 1rem;
    background-color: #A306B6;
    color: white;
}
{% endcapture %}


{% include playground.html
  id="challenge-solution"
  initial_html=my_html
  initial_css=my_css
%}
