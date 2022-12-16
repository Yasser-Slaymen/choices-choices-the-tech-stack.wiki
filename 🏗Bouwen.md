Na de ontwerpfase,b en ik verdergegaan naar de bouwfase. Tijdens dit project ben ik bezig geweest met Sveltekit en Prismic.

## React
React is een op JavaScript gebaseerde UI-ontwikkelingsbibliotheek. Facebook en een open-source ontwikkelaarscommunity runnen het. Hoewel React eerder een bibliotheek dan een taal is, wordt het veel gebruikt bij webontwikkeling. De bibliotheek verscheen voor het eerst in mei 2013 en is nu een van de meest gebruikte frontend-bibliotheken voor webontwikkeling.
## Prismic
Ik heb het Headless CMS Prismic.io gebruikt. Hierbij worden de tabellen met behulp van Prismic gefetched. daarna de data renderen in mijn project.
## Code 
```
import {Component} from 'react'
import image from '../images/we-love.png'
import './Header.css'
class Header extends Component {
    render() {
        return (
            <nav>
             
                 <picture className='logo'>
                    <img className='img-logo' src={image} alt='imag'/>
                 </picture>
    
                
                <h1>Studiejaar 2022-2023</h1>

            </nav>

        )
    }
}
export default Header;
```