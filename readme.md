

CSS-arv betyder att vissa css egenskaper på en förälder förs vidare till barnen om barnen har inte egen värde

I min Hero-kod är .hero föräldern. Där har jag satt color: #fde68a; och font-family: sans-serif;.

Barnen, till exempel h1 och p, har ingen egen color. Därför ärver de textfärgen från .hero (föräldern) automatiskt.

padding och background-color är däremot inte ärvs på samma sätt.

Jag kan skapa hero när jag använder header eller section gärna med klass.