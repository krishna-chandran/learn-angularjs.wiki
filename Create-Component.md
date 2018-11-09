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
&lt;div id=&quot;container&quot;&gt;
  &lt;app-sidebar&gt;&lt;/app-sidebar&gt;

  &lt;div id=&quot;content&quot;&gt;
    &lt;router-outlet&gt;&lt;/router-outlet&gt;
  &lt;/div&gt;
&lt;/div&gt;
</code>
</pre>

3. sidebar.component.html

<pre>
<code>
&lt;nav&gt;
  &lt;ul&gt;
    &lt;li&gt;
      &lt;a routerLink=&quot;&quot;&gt;
        &lt;i class=&quot;material-icons&quot;&gt;supervised_user_circle&lt;/i&gt;
      &lt;/a&gt;
    &lt;/li&gt;
    &lt;li&gt;
        &lt;a routerLink=&quot;posts&quot;&gt;
          &lt;i class=&quot;material-icons&quot;&gt;message&lt;/i&gt;
        &lt;/a&gt;
      &lt;/li&gt;
  &lt;/ul&gt;
&lt;/nav&gt;
</code>
</pre>

4. sidebar.component.scss
<pre><code>
nav {
    background: #2D2E2E;
    height: 100%;

    ul {
        list-style-type: none;
        padding: 0;
        margin: 0;

        li {

            a {
                color: #fff;
                padding: 20px;
                display: block;
            }

            .activated {
                background-color: #00a8ff;
            }
        }
    }
    
}
</code>
</pre>
5. index.html

   Add below lines inside head tag

<pre>
<code>
&lt;link href=&quot;https://fonts.googleapis.com/icon?family=Material+Icons&quot;
      rel=&quot;stylesheet&quot;&gt;
&lt;link href=&quot;https://fonts.googleapis.com/css?family=Montserrat:300,700&quot; rel=&quot;stylesheet&quot;&gt;
</code>
</pre>

6. style.css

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

7. routing.module.ts

<pre><code>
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



