1. Create service
<pre><code>
ng generate service data
</code></pre>

2. /src/app/data.service.ts

<pre>
<code>
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
constructor(private http: HttpClient) { }

  getUsers() {
    return this.http.get('https://jsonplaceholder.typicode.com/users')
  }
</code>
</pre>

3. app.modules.ts
<pre>
<code>
import { HttpClientModule } from '@angular/common/http';  // <-Add here
@NgModule({
  imports: [
     HttpClientModule,  // <-Add here
  ]
})
<code>
</pre>

4. src/app/users/users.component.ts

<pre> 
<code>
import { DataService } from '../data.service';
import { Observable } from 'rxjs';

export class UsersComponent implements OnInit {

  users$: Object;
  
  constructor(private data: DataService) { }

  ngOnInit() {
    this.data.getUsers().subscribe(
      data => this.users$ = data 
    );
  }

}
</code>
</pre>

5.  /src/app/users/users.component.html

<pre>
<code>
<h1>Users</h1>

<ul>
  <li *ngFor="let user of users$">
    <a routerLink="/details/{{user.id}}">{{ user.name }}</a>

    <ul>
      <li>{{ user.email }}</li>
      <li><a href="http://{{ user.website }}">{{ user.website }}</a></li>
    </ul>
  </li>
</ul>
</code>
<pre>