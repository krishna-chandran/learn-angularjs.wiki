1. To Create component, run this command
<pre><code>
   ng generate component sidebar
   ng generate component post
   ng generate component details
   ng generate component users
</code></pre>
2. app.component.html

   Remove all and add the below lines.
<pre>
<code>
&ltdiv id="container"&gt
  &ltapp-sidebar&gt&lt/app-sidebar&gt

  &ltdiv id="content"&gt
    &ltrouter-outlet&gt&lt/router-outlet&gt
  &lt/div&gt
&lt/div&gt
</code>
</pre>

3. sidebar.component.html

<pre>
<code>
&ltnav&gt
  &ltul&gt
    &ltli&gt
      &lta routerLink=""&gt
        &lti class="material-icons"&gtsupervised_user_circle&lt/i&gt
      &lt/a&gt
    &lt/li&gt
    &ltli&gt
        &lta routerLink="posts"&gt
          &lti class="material-icons"&gtmessage&lt/i&gt
        &lt/a&gt
      &lt/li&gt
  &lt/ul&gt
&lt/nav&gt
</code>
</pre>

4. index.html

   Add below lines inside head tag

</pre>
<code>
&ltlink href="https://fonts.googleapis.com/icon?family=Material+Icons"
      rel="stylesheet"&gt
&ltlink href="https://fonts.googleapis.com/css?family=Montserrat:300,700" rel="stylesheet"&gt
</code>
</pre>

5. style.css

<pre><code>
body {
     margin: 0;
     background: #F2F2F2;
     font-family: 'Montserrat', sans-serif;
     height: 100vh;
}

#container {
    display: grid;
    grid-template-columns: 70px auto;
    height: 100%;

    #content {
        padding: 30px 50px;

        ul {
            list-style-type: none;
            margin:0;padding:0;
        
            li {
                background: #fff;
                border-radius: 8px;
                padding: 20px;
                margin-bottom: 8px;
        
                a {
                    font-size: 1.5em;
                    text-decoration: none;
                    font-weight: bold;
                    color:#00A8FF;
                }
        
                ul {
                    margin-top: 20px;
                    
                    li {
                        padding:0;
        
                        a {
                            font-size: 1em;
                            font-weight: 300;
                        }
                    }
                }
            }
        }
    }
}
</code>
</pre>

6. routing.module.ts

<pre><code>
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { UsersComponent } from './users/users.component';
import { DetailsComponent } from './details/details.component';
import { PostsComponent } from './posts/posts.component';

const routes: Routes = [
  {
    path: '',
    component: UsersComponent
  },
  {
    path: 'details/:id',
    component: DetailsComponent
  },
  {
    path: 'posts',
    component: PostsComponent
  },
];
</code>
</pre>
Now navigation should work!



