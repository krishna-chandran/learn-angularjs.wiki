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
import { HttpClientModule } from '@angular/common/http';  // &lt;-Add here
@NgModule({
  imports: [
     HttpClientModule,  // &lt;-Add here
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
&lt;h1&gt;Users&lt;/h1&gt;

&lt;ul&gt;
  &lt;li *ngFor=&quot;let user of users$&quot;&gt;
    &lt;a routerLink=&quot;/details/{{user.id}}&quot;&gt;{{ user.name }}&lt;/a&gt;

    &lt;ul&gt;
      &lt;li&gt;{{ user.email }}&lt;/li&gt;
      &lt;li&gt;&lt;a href=&quot;http://{{ user.website }}&quot;&gt;{{ user.website }}&lt;/a&gt;&lt;/li&gt;
    &lt;/ul&gt;
  &lt;/li&gt;
&lt;/ul&gt;
</code>
</pre>