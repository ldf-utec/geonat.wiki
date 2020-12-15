# Documentación del proyecto

## Links de interés
* Muy buena web sobre Java: https://kodejava.org/
* Uso avanzado de Enums: http://raulavila.com/2015/02/enums-java/
* ejempolo de DAO query:
  >       `public static Country findByName(String name) {
  >          List<Country> results = entityManager
  >                .createNamedQuery("Country.findByName", Country.class)
  >                .setParameter("name", name).getResultList();
  >          return results.isEmpty() ? null : results.get(0);
  >      }` 
  > Fuente:  https://stackoverrun.com/es/q/2202047

***


* Uso de EGit: 
  > https://www.baeldung.com/egit

  > https://www.vogella.com/tutorials/EclipseGit/article.html
  
  > https://www.baeldung.com/egit

  > Deshacer cambios https://www.atlassian.com/es/git/tutorials/undoing-changes

***

* Packaging Applications: https://docs.oracle.com/javaee/6/tutorial/doc/bnaby.html


***

## Apuntes
* Para elminar del índice de git archivos que no deseamos que rastree más, por ejemplo los .class: "git rm -r --cached *.class"
  Link: https://stackoverflow.com/questions/14251253/how-not-to-display-the-class-in-git