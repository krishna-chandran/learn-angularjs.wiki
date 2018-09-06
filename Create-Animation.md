1. Install animation library

<pre>
<code>
npm install @angular/animations@latest --save
</code>
</pre>

2. /src/app/app.module.ts

<pre>
<code>
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';

@NgModule({
  ...
  imports: [
    // other modules removed for brevity
    BrowserAnimationsModule
  ],
})
</code>
</pre>

3. /src/app/users/users.component.ts
<pre>
<code>
import { trigger,style,transition,animate,keyframes,query,stagger } from '@angular/animations';


@Component({
  selector: 'app-users',
  templateUrl: './users.component.html',
  styleUrls: ['./users.component.scss'],

  // Add this:
  animations: [
    trigger('listStagger', [
      transition('* <=> *', [
        query(
          ':enter',
          [
            style({ opacity: 0, transform: 'translateY(-15px)' }),
            stagger(
              '50ms',
              animate(
                '550ms ease-out',
                style({ opacity: 1, transform: 'translateY(0px)' })
              )
            )
          ],
          { optional: true }
        ),
        query(':leave', animate('50ms', style({ opacity: 0 })), {
          optional: true
        })
      ])
    ])
  ]
})
</code>
</pre>

4. /src/app/users/users.component.html

<pre>
<code>
&lt;ul [@listStagger]=&quot;users$&quot;&gt;
</code>
</pre>