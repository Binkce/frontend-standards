# UX Writing

Defines how the text of an interface is written. Read it before writing or changing a text the user can see.

The examples are in French and in English; the rules apply to any language. Legal texts keep their mandated wording.

## 1. Text by situation

| Situation     | What it says                                                           | French                                                                   | English                                                                  |
|:--------------|:-----------------------------------------------------------------------|:-------------------------------------------------------------------------|:-------------------------------------------------------------------------|
| Button        | The verb and the thing, 4 words at most                                | « Suspendre le compte »                                                  | "Suspend the account"                                                    |
| Confirmation  | The title asks the question with the name, the button repeats its verb | « Supprimer le projet « Alpha » ? »                                      | "Delete the project “Alpha”?"                                            |
| Consequence   | What changes, and for whom; that it is permanent when it is            | « Cette action est définitive. »                                         | "You can’t undo this."                                                   |
| Error         | What happened, then what to do, in 2 sentences                         | « La demande n’a pas abouti. Vérifiez votre connexion, puis réessayez. » | "Your request didn’t go through. Check your connection, then try again." |
| Field error   | What to enter, with an example                                         | « Saisissez un numéro complet, comme +33 6 12 34 56 78. »                | "Enter a full number, like +33 6 12 34 56 78."                           |
| Success toast | The thing, then the past participle                                    | « Projet supprimé. »                                                     | "Project deleted."                                                       |
| Empty state   | What is missing, then what will appear or how to add it                | « Aucun projet pour le moment »                                          | "No projects yet"                                                        |
| No result     | That nothing matches, then the way out                                 | « Aucun résultat ne correspond à ces filtres »                           | "No results match these filters"                                         |
| Placeholder   | An example, never an instruction or the label                          | « Ex. : refonte de la page d’accueil »                                   | "E.g. home page redesign"                                                |

## 2. Rules

* **Never a button without its action.** No « OK », « Oui », « Confirmer » or « Valider » alone. « Enregistrer », « Fermer », « Continuer » and « Modifier » stand alone when the window or the row already names the thing.
* **Never "Are you sure?".** The title names the action and what it acts on.
* **Never blame.** No « invalide », « incorrect » or « obligatoire »: the text says what is expected.
* **Never a technical message.** An error code is turned into a text of the content module; an unknown error gets a generic text.
* **« Saisissez » for a typed value, « Choisissez » for a selection.** "Enter" and "Choose" in English.
* **Sentence case and numerals.** Only the first word and names take a capital; numbers are digits (« 4 semaines », "4 weeks").
* **Contractions in English**: "can’t", "you’ll". One spelling, British or American, is chosen for the whole product.
* **Typographic characters**: ’ and …, « » in French, “ ” in English.
* **A sentence is one entry.** When it holds a name, a date or a number, the entry is a function (`archiveTitle: (name: string) => …`), never pieces joined in a component: the order of words changes with the language.
* **One concept has one name**, in every screen: a user who reads "remove" here and "delete" there looks for a difference.
* **All languages change together.** One language types the others, so a missing key fails the type check; a text whose meaning changes is rewritten in each.
