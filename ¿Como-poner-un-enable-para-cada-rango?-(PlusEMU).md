Te salvas porque lo acabo de hacer,

Vas a HabboHotel/Rooms/RoomUserManager.cs

Buscas Session.GetHabbo().Effects().ApplyEffect(102)

Arriba hay un if, éste significa si el usuario tiene mod tools se le aplicará el efecto por tanto puedes hacer una línea parecida a ésta reemplazando el if y el Session.GetHabbo().Effects().ApplyEffect(102)


If (Session.GetHabbo().Rank == 4)
     Session.GetHabbo().Effects().ApplyEffect(178)
else if (Session.GetHabbo().Rank == 5)
     Session.GetHabbo().Effects().ApplyEffect(102)
else if (Session.GetHabbo().Rank >= 6)
     Session.GetHabbo().Effects().ApplyEffect(102)
Estas líneas significan:

1er if - Si el usuario tiene rango 4 se le aplicará el efecto 178.
2do if - Si el usuario tiene rango 5 se le aplicará el efecto 102.
3er if - Si el usuario tiene rango 6 o superior se le aplicará el efecto 102.

Si quieres poner uno para cada rango sólo agrega más else if con el mismo formato, sólo cambias el id del rango.

En mi casi yo lo uso en la base de datos para no estar editando esas líneas para cambiar el efecto o el rango del efecto...

Espero que te sirva, saludos.