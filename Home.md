Przygotowano wersję "research" aplikacji, która pokazuje wykorzystanie mechanizmu informowania o wykorzystaniu **cookies**.
W pliku index.html zaznaczono jakie dodatkowe moduły npm trzeba doinstalować, aby całość poprawnie działała.

W samym pliku index.html nic istotnego nie ma.

W pliku **app.modules.ts** trzeba zwrócić uwagę na linie :

  **import { BrowserModule } from '@angular/platform-browser';**

  **import { CookieLawModule } from 'angular2-cookie-law';**

  **import { BrowserAnimationsModule } from '@angular/platform-browser/animations';**


oraz w sekcji 

@NgModule({

...

  imports: [

    BrowserModule,
    CookieLawModule,
    BrowserAnimationsModule,

  ],


W pliku **app.component.ts** nic istotnego nie ma.

W pliku **app.component.html** warto zwrócić uwagę na wywołanie komponentu **app-cookielaw**.


Przechodząc do komponentu **CookielawComponent**, 

w pliku **cookielaw.component.ts** również nie ma nic istotnego, 

wywołanie gotowej biblioteki jest z poziomu pliku **cookielaw.component.html**, przy czym warto pamiętać, że parametry :

- position="top"  - określa położenie komunikatu 

- name="cookieKaskada"  - określa nazwę pliku cookie

Po wyłączeniu komunikatu, aby go ponownie włączyć należy go usunąć w opcjach przeglądarki lub ją wyłączyć i ponownie uruchomić (plik cookie jest tzw. "sesyjny").

Rozwiązanie zaczerpnięte m.in. ze strony : *https://www.npmjs.com/package/angular2-cookie-law*