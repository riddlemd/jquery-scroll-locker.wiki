Init scrollLock (will automatically lock element) document

`$(document).scrollLocker();`

Unlock document

`$(document).scrollLocker('unlock');`

Init iframe (without automatically locking element)

`$('iframe').scrollLocker({autoLock:false});`

Lock iframe

`$('iframe').scrollLocker('lock');`

Unlock iframe

`$('iframe').scrollLocker('unlock');`