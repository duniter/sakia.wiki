##Recette version 0.9.0##
### Bugs ###
#### Certification non-membre ####
**X**
>
    Traceback (most recent call last):
      File "/home/inso/code/ucoin/cutecoin/src/cutecoin/gui/wot_tab.py", line 143, in member_informations
        self.parent.member_informations(person)
      File "/home/inso/code/ucoin/cutecoin/src/cutecoin/gui/community_tab.py", line 114, in member_informations
        dialog = MemberDialog(self.account, self.community, person)
      File "/home/inso/code/ucoin/cutecoin/src/cutecoin/gui/member.py", line 26, in __init__
        join_date = self.person.get_join_date(self.community)
      File "/home/inso/code/ucoin/cutecoin/src/cutecoin/core/person.py", line 52, in __call__
        value = self.func(inst, community)
      File "/home/inso/code/ucoin/cutecoin/src/cutecoin/core/person.py", line 222, in get_join_date
        raise MembershipNotFoundError(self.pubkey, community.name)
    cutecoin.tools.exceptions.MembershipNotFoundError: Erro

###Page accueil###
* **X** Icônes bouton page d'accueil tronqués.
* Si je clique sur le lien download ou sur le bouton "plus d'infos", j'ai une erreur Qt :

>      
>      (process:25891): GLib-CRITICAL **: g_slice_set_config: assertion 'sys_page_size == 0' failed

###Network###
* **X** Texte noir sur fond rouge trop sombre quand serveur down, éclaircir le rouge ou bien mettre en blanc la couleur du texte.
* **X** Le tri par défaut ne correspond pas au tri de la colonne pubkey qui contient la flèche de tri. 

###Threads###
* **X** Bug sur le watch blockchain :

>     Traceback (most recent call last):
>       File "/home/vit/Documents/dev/python/cutecoin/src/cutecoin/core/watching/blockchain.py", line 39, in watch
>         self.community.new_block_mined.emit(block_number)
>     TypeError: Community.new_block_mined[] signal has 0 argument(s) but 1 provided


###Wallets###
* L' unité de la colonne "amount" doit être affichée dans le header comme pour les transactions. (ne pas les répéter à chaque ligne)
* **X** Dans configure, j'ajoute un wallet et boum :

>     Traceback (most recent call last):
>       File "/home/vit/Documents/dev/python/cutecoin/src/cutecoin/models/txhistory.py", line 159, in rowCount
>         return len(self.transfers)
>       File "/home/vit/Documents/dev/python/cutecoin/src/cutecoin/models/txhistory.py", line 156, in transfers
>         return self.account.transfers(self.community)
>       File "/home/vit/Documents/dev/python/cutecoin/src/cutecoin/core/account.py", line 262, in transfers
>         for transfer in w.transfers(community):
>       File "/home/vit/Documents/dev/python/cutecoin/src/cutecoin/core/wallet.py", line 408, in transfers
>         return self.caches[community.currency].transfers
>     KeyError: 'meta_brouzouf'

* **X** Bug menu contextuel sur un wallet :

>     Traceback (most recent call last):
>       File "/home/vit/Documents/dev/python/cutecoin/src/cutecoin/gui/wallets_tab.py", line 126, in wallet_context_menu
>         menu = QMenu(model.data(index, Qt.DisplayRole), self)
>     TypeError: arguments did not match any overloaded call:
>       QMenu(QWidget parent=None): argument 1 has unexpected type 'int'
>       QMenu(str, QWidget parent=None): argument 1 has unexpected type 'int'

* L'affichage de "Your Web of Trust" est erroné (trop de certifications si on compare au graphe...), il ne faut pas compter les certifications expirées...
* La création d'un wallet dérivé devrait être facile et accessible depuis l'onglet wallet (v1.0.0...).
* Si je fais un transfert entre 2 wallets. Il est affiché en italique. Je vais dans Account/Configure et j'ajoute un nouveau Wallet. La page d'accueil recharge le compte complètement et je perds mon transfert !
  * Inso: Should transfers between wallets be displayed in the first place ?
* Si je vais dans Account/Configure, next, je ne fais rien, puis annuler, le compte est quand même rechargé...
  * Inso : Fixed in current dev branch ?

###Transactions###
* Il faudrait ajouter les 2 totaux des colonnes payments/deposits et la différence entre les deux (balance), pour la sélection affichée. (1.0.0...)

###Community###
* L'icône de l'onglet community ressemble à un gif de chargement... Peut-être réutiliser celui de l'onglet "members" que est plus parlant.

---
### Structure (Work in progress...)

    | Money Name |
         |
    | Wallets | Transactions | Community | Informations |
                     |             |            

***

    | Transactions |
          |
    | History | Charts |

***

    | Community |
         |
    | Members | WoT | Charts |
