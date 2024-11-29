Header:


"Misiunea noastra" section: 

TITLE: 
- the padding between the title and elements next to it is : padding: 2.4rem 0 2rem;
- the font-family for the text : Roboto
- text-align:center
- dimension : H2

INFO TEXT
- font-size : 1.6 rem
- text-align: left

"Cum poti ajuta tu" section: 

"De ce sa ajuti" section:

"Echipa" section:


Footer:

-some css styles for the footer section : 

  padding: 11.2rem 8rem 3.2rem 8rem;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  gap: 5.2rem;

- some css styles for links and text : 

  .footer-social {
    &__links {
      list-style-type: none;
      display: flex;
      flex-direction: row;
      justify-content: center;
      align-items: center;
      gap: 2.4rem;

      li {
        cursor: pointer;
    
        a img {
        width: 4rem;
        height: 4rem;
        }

        a img:hover {
        filter: invert(44%) sepia(9%) saturate(2875%) hue-rotate(126deg)
          brightness(85%) contrast(77%);
        transition: filter 0.3s ease;
        }
      }
    }
  }

  .footer-bottom {
    display: flex;
    flex-direction: column;
    text-align: center;

    p {
      padding: 1rem;
      font-size: 1.8rem;
    }

    h4 {
      font-size: 2rem;
    }
  }
}



