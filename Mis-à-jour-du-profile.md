# 1 - Définition :  

le profile c'est l'ensemble des données personnelles d'une personne (son nom, prénom, date de naissance, numéro de portable, optins(paramètres de communication), sexe ..etc ) 
en plus des données qui sont communes à tout le foyer auquel elle appartient (adresse, code population..etc)  
  
# 2 - Quand met-on à jour un profile ? (les ws qui permettent la mise à jour du profile)     

## Newsletter :  

- lors de l'inscription à la newsletter, setSubscribe : si la personne est reconnue dans nos bases   

## PLE : Espace Client :   

- Création de compte ; putPleAccount : lors de la création de compte PLE, si la personne est reconnue dans nos bases   
- Mise jour des données : setProfile : la personne peut se connecter sur son PLE pour mettre à jour ses informations   

## CXO : Poste Vendeur      

- Le vendeur peut modifier les informations d'une personne via le service setProfile   

## BE : Booking Engine   

- Affectation des voyageurs sur un booking : setBookingAttendees : si la personne est reconnue dans nos bases   

## PUTIN :   

- putin? Mise jour des données   

# 3- Le service setProfile (dans foyerService)   
## Appelé dans :   

BeChinaController par le WS setBookingAttendees   
profileController par le WS setProfile   
ProposalAttendeesService par la fonction validationInfosClient utilisée par le WS setProposalAttendees   
ProposalAttendeesService par la fonction validationInfosProspect utilisée par le WS setProposalAttendees   
PutInReaderService par la fonctin onMessage   
ATTENTION ‼ : setSubscribe et PutPleAccount ne passent pas par ce service :   

## H2 Paramètres d'appel:   

Foyer foyer,   
Filiation filiation,   
String codeLangue,   
Modifications modif,   
int neolid,   
String codCanal,   
String userId,   
BusinessUnit bu : BU de la locale du site appelant   

# H1 4- Cinématique du setProfile (dans foyerService)   
## H2 1- maj des infos de la personne : 

foyerservice.updatePersonPLE(foyer, filiation, codCanal, userId,   modif, personIdResult.getPersonType(), neolid, bu);

[CLIFICM_REQ](http://moytux:10080/gitlab/Client/clic/blob/d56946f15a4462fe0ad2c7d33ba3d6a481d477bc/clic-business/clic-persistence/src/main/java/com/clubmed/services/clic/dao/PS/CLIFICM_REQ.java)

## H2 2- gestion des téléphones du foyer (office et domicile)
 deleteOrUpdatePhones(foyer, codeLangue, codCanal, userId)   => CLITCLM_REQ   

## H2 3- gestion du téléphone portable de la personne + topSm : 
updatePersonPhoneAndSms(foyer.numClient, filiation.numFiliation, userId,foyer.typeFoyer, locpor,filiation.telephonePortable, "", foyer.topTelephone,filiation.topSms.toString()
=> CLITFIM la PS exclamation   

## H2 4-insertionDocument => CLIPPTM la PS ❗   
## H2 5-Création/Mise à jour données UTF8     
=> UNCLCLM=>la PS ❗     
=> UNCLFIM=>la PS ❗   
=> UNIPPTM=>la PS ❗   