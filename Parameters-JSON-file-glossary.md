# Liste des cles JSON lues par `ParametersManager`

Source analysee : `src/ParametersManager.cpp`

## Racines

- `GRID_PARAMETERS` : regroupe les parametres relatifs a la grille d'etat
- `SYSTEM_PARAMETERS`: regroupe les parametres relatifs au systeme dynamique
- `ALGORITHM_PARAMETERS`: regroupe les parametres relatifs a l'algorithme de calcul 
- `CONTROL_PARAMETERS`: regroupe les parametres relatifs au controle
- `TRAJECTORY_PARAMETERS` : regroupe les parametres relatifs aux trajectoires
- `MODEL_PARAMETERS`: regroupe les parametres relatifs au modele dynamique, avec des cles dynamiques ( choisies par l'utilisateur)

## `GRID_PARAMETERS`

- `OUTPUT_FILE_PREFIX` : prefixe des fichiers de sortie
- `GRID_METHOD`: methode de construction de la grille d'etat, parmi les suivantes:
  - `BS` : fonction caractétristique 
  - `MM` : Micro-Macro ( représentation de l'ensemble par fonction valeur)
  - `HBS` : Hybrid BS (representation de l'ensemble par fonction caractéritique, avec une partie continue et une partie discrete)
  - `HMM` : Hybrid MM (representation de l'ensemble par fonction valeur, avec une partie continue et une partie discrete)
- `STATE_DIMENSION` : dimension de l'espace d'etat
- `STATE_MAX_VALUES` : valeurs maximales de chaque dimension de l'espace d'etat
- `STATE_MIN_VALUES` : valeurs minimales de chaque dimension de l'espace d'etat
- `STATE_GRID_POINTS` : nombre de points de grille par dimension de l'espace d'etat
- `STATE_PERIODIC` : liste de booleens indiquant si chaque dimension de l'espace d'etat est periodique ou non
- `GRID_MAIN_DIR` : direction principale de la grille, un entier entre 0 et n-1. Uniquement pour les grilles de type BS et HBS
- `SLICE_DIRECTIONS` : liste d'entiers indiquant les directions de coupe pour la sauvegarde d'une coupe : 1: direction fixée, 0: direction libre dans la coupe. 
- `SLICE_LEVELS` : liste d'entiers indiquant les niveaux de coupe pour la sauvegarde d'une coupe. 
- `SLICE_LEVELS_DISCRETE` : liste d'entiers indiquant les niveaux de coupe pour la partie discrete de la grille, uniquement pour les systemes DD
- `LOWER_LIMIT_IS_NOT_CONSTRAINT` : liste de booleens indiquant si les limites inferieures de chaque dimension de l'espace d'etat sont des contraintes ou non. true signifie que le dépassement de la limite inférieure est autorisé. 
- `UPPER_LIMIT_IS_NOT_CONSTRAINT` : liste de booleens indiquant si les limites superieures de chaque dimension de l'espace d'etat sont des contraintes ou non. true signifie que le dépassement de la limite supérieure est autorisé.
- `HYBRID_CONTINUOUS_SUBGRID` : pour les systèmes hybrides uniquement. regroupe les parametres relatifs a la partie continue de la grille d'etat
- `HYBRID_DISCRETE_SUBGRID` : pour les systèmes hybrides uniquement. regroupe les parametres relatifs a la partie discrete de la grille d'etat

### `GRID_PARAMETERS.HYBRID_CONTINUOUS_SUBGRID`

- `STATE_DIMENSION` : dimension de la partie continue de l'espace d'etat
- `GRID_MAIN_DIR` : direction principale de la partie continue de la grille, un entier entre 0 et n-1. Uniquement pour les grilles de type HBS
- `STATE_MAX_VALUES` : valeurs maximales de chaque dimension de la partie continue de l'espace d'etat
- `STATE_MIN_VALUES` : valeurs minimales de chaque dimension de la partie continue de l'espace d'etat
- `UPPER_LIMIT_IS_NOT_CONSTRAINT` : liste de booleens indiquant si les limites superieures de chaque dimension de la partie continue de l'espace d'etat sont des contraintes ou non. true signifie que le dépassement de la limite supérieure est autorisé.
- `LOWER_LIMIT_IS_NOT_CONSTRAINT` : liste de booleens indiquant si les limites inferieures de chaque dimension de la partie continue de l'espace d'etat sont des contraintes ou non. true signifie que le dépassement de la limite inférieure est autorisé.
- `SLICE_LEVELS` : liste d'entiers indiquant les niveaux de coupe pour la partie continue de la grille, uniquement pour les systemes hybrides
- `SLICE_DIRECTIONS` : liste d'entiers indiquant les directions de coupe pour la partie continue de la grille, uniquement pour les systemes hybrides : 1: direction fixée, 0: direction libre dans la coupe.
- `STATE_PERIODIC` : liste de booleens indiquant si chaque dimension de la partie continue de l'espace d'etat est periodique ou non, uniquement pour les systemes hybrides
- `STATE_GRID_POINTS` : nombre de points de grille par dimension de la partie continue de l'espace d'etat, uniquement pour les systemes hybrides

### `GRID_PARAMETERS.HYBRID_DISCRETE_SUBGRID`

- `STATE_DIMENSION` : dimension de la partie discrete de l'espace d'etat
- `SLICE_LEVELS_DISCRETE` ; liste d'entiers indiquant les niveaux de coupe pour la partie discrete de la grille, uniquement pour les systemes hybrides
- `SLICE_DIRECTIONS` : liste d'entiers indiquant les directions de coupe pour la partie discrete de la grille, uniquement pour les systemes hybrides : 1: direction fixée, 0: direction libre dans la coupe.
- `STATE_GRID_POINTS` : nombre de points de grille par dimension de la partie discrete de l'espace d'etat, uniquement pour les systemes hybrides

## `SYSTEM_PARAMETERS`

- `LIPSCHITZ_CONSTANT_COMPUTE_METHOD` : methode de calcul de la constante de Lipschitz du systeme dynamique, parmi les suivantes:
  - `ANALYTIC` : calcul analytique de la constante de Lipschitz, a partir d'une valeur donnee par l'utilisateur avec la cle `LIPSCHITZ_CONSTANT`
  - `ANALYTIC_CALC` : calcul semi-analytique de la constante de Lipschitz, a partir de la fonction jacobian donnant la Jacobienne de la dynamique. Cette fonction doit être définie dans le modèle .cpp par l'utilisateur
  - `NUMERIC` : calcul numerique de la constante de Lipschitz, a partir d'une approximation numerique de la Jacobienne du systeme dynamique
- `DYN_BOUND_COMPUTE_METHOD` : methode de calcul de la borne sur la dynamique, parmi les suivantes:
  - `ANALYTIC` : calcul analytique de la borne sur la dynamique, a partir d'une valeur donnee par l'utilisateur avec la cle `DYN_BOUND`
  - `ANALYTIC_CALC` : calcul semi-analytique de la borne sur la dynamique, a partir de la fonction localDynBounds donnant la Jacobienne de la dynamique. Cette fonction doit être définie dans le modèle .cpp par l'utilisateur
  - `NUMERIC` : calcul numerique de la borne sur la dynamique, a partir d'une approximation numerique de la Jacobienne du systeme dynamique
- `LIPSCHITZ_CONSTANT` : valeur de la constante de Lipschitz du systeme dynamique, uniquement si `LIPSCHITZ_CONSTANT_COMPUTE_METHOD` est `ANALYTIC`
- `DYN_BOUND` : valeur de la borne sur la dynamique, uniquement si `DYN_BOUND_COMPUTE_METHOD` est `ANALYTIC`
- `DYNAMICS_TYPE` : type de dynamique, parmi les suivantes:
- 'CC' : dynamique continue en temps et en espace d'etat
- 'DC' : dynamique discrete en temps et continue en espace d'etat
- 'DD' : dynamique discrete en temps et en espace d'etat
-  'CH' : dynamique hybride continue en temps, avec une partie continue et une partie discrete de l'espace d'etat
- 'DH' : dynamique hybride discrete en temps, avec une partie continue et une partie discrete de l'espace d'etat
- `IS_TIMESTEP_GLOBAL` : booleen indiquant si le pas de temps est global ou non. Si true, le pas de temps est le même pour tous les points de la grille d'etat. Si false, le pas de temps peut varier d'un point de la grille à l'autre, en fonction de la dynamique du systeme
- `TIME_DISCRETIZATION_SCHEME` : scheme de discretisation temporelle pour les systemes continus en temps, parmi les suivants:
- 'EL' : Euler explicite
- 'RK2' : Runge-Kutta d'ordre 2
- 'RK4' : Runge-Kutta d'ordre 4
- `TIME_STEP_FACTOR` : facteur de multiplication pour le pas de temps, uniquement pour les systemes continus en temps. 
- `COST_LIPSCHITZ_CONSTANT` : constante de Lipschitz de la fonction de cout, uniquement pour les systemes continus en temps. Cette constante est utilisee pour le calcul de la borne sur le cout, uniquement pour les systèmes mincro-macro continus en temps.
- `TIME_HORIZON` : horizon temporel pour les problèmes à horizon de teps fini.
- `COST_BOUND_CONSTANT` : constante pour le calcul de la borne sur le cout, uniquement pour les systèmes mincro-macro continus en temps. Cette constante est utilisee pour le calcul de la borne sur le cout, uniquement pour les systèmes mincro-macro continus en temps.

## `ALGORITHM_PARAMETERS`

- `COMPUTE_MIN_TIME` : booleen indiquant si la fonction de temps minmal dot être calculée. Seulement pour les problèmes avec cible
- `GRID_REFINMENTS_NUMBER` : uniquement pour les grilles de type BS . Permet d'utiliser l'option de raffinnement progressifs de la grille. C'est une optimisation de l'algorithme pour de meilleures performances dans certains cas.
- `COMPUTE_VIABLE_SET : booleen indiquant si l'ensemble viable doit être calculé ou non. Si false, l'ensemble sera rechargé depuis la sauvegarde du dernier calcul. Permet de travailler avec l'ensembvle sans le recalculer ( générer des trajectoires, faire des sauvegardes).
- `SET_TYPE` : type d'ensemble à calculer, parmi les suivants:
- 'VIAB' : noyau de viabilité
- 'CAPT' : bassin de capture
- 'VIABG' : noyau de viabilité garanti
- `ITERATION_STOP_LEVEL` : donne la possibilité d'arrêter les itérations en dessous d'un seuil de nombre de points enlevés.
- `SAVE_SUBLEVEL` : booleen indiquant si les sous-niveaux de l'ensemble viable doivent être sauvegardés ou non. Un sous-niveau correspond à l'ensemble des points qui ont été enlevés à une itération donnée de l'algorithme. Uniquement pour les grilles MM
- `LEVEL` : niveau de l'ensemble viable à sauvegarder, uniquement pour les grilles de type MM.
- `SAVE_VIABSET_LIGHT` : booleen indiquant si une version "light" de l'ensemble viable doit être sauvegardée ou non. Cette version "light" ne contient que les points de la griille qui se trouvent dans le noyau de viabilité. 
- `INTERMEDIATE_SAVINGS` : unquement pour le sgrilles de type BS et dans le cas où les raffinements progressifs de la grille sont activés. Permetd e sauvegarder le noyau pour chaque rafinnement.
- `SAVE_BOUNDARY` : booleen indiquant si la frontière de l'ensemble viable doit être sauvegardée ou non. 
- `SAVE_PROJECTION` : booleen indiquant si la projection de l'ensemble viable doit être sauvegardée ou non.
  - `SAVE_SLICE`: booleen indiquant si une coupe de l'ensemble viable doit être sauvegardée ou non.
- `SAVE_SLICE_BOUND` : booleen indiquant si la frontière de la coupe de l'ensemble viable doit être sauvegardée ou non. 
- `PROJECTION_AXIS` : liste d'entiers indiquant les axes de projection pour la sauvegarde de la projection de l'ensemble viable. 


## `CONTROL_PARAMETERS`

- `CONTROL_DIMENSION` : dimension de l'espace de controle
- `CONTROL_MAX_VALUES` : valeurs maximales de chaque dimension de l'espace de controle
- `CONTROL_MIN_VALUES` : valeurs minimales de chaque dimension de l'espace de controle
  - `CONTROL_GRID_POINTS` : nombre de points de grille par dimension de l'espace de controle.
- `CONTROL_TYCHASTIC_DIMENSION` : dimension de la partie tychastique de l'espace de controle
- `CONTROL_TY_MAX_VALUES`: valeurs maximales de chaque dimension de la partie tychastique de l'espace de controle
  - `CONTROL_TY_MIN_VALUES`: valeurs minimales de chaque dimension de la partie tychastique de l'espace de controle
  - `CONTROL_TY_GRID_POINTS` : nombre de points de grille par dimension de la partie tychastique de l'espace de controle
- `CONTROL_HYBRID_TRANSITION_DIMENSION` : dimension de la partie de transition hybride de l'espace de controle, uniquement pour les systemes hybrides
- `CONTROL_HT_MAX_VALUES`: valeurs maximales de chaque dimension de la partie de transition hybride de l'espace de controle, uniquement pour les systemes hybrides
- `CONTROL_HT_MIN_VALUES`: valeurs minimales de chaque dimension de la partie de transition hybride de l'espace de controle, uniquement pour les systemes hybrides
- `CONTROL_HT_GRID_POINTS`: nombre de points de grille par dimension de la partie de transition hybride de l'espace de controle, uniquement pour les systemes hybrides

## `TRAJECTORY_PARAMETERS`

- `DEFAULT_VALUES` : regroupe les parametres par defaut pour les trajectoires, qui peuvent etre utilises pour toutes les trajectoires ou pour une trajectoire specifique
- `TRAJECTORY_SPECIFIC_VALUES`

### `TRAJECTORY_PARAMETERS` (par trajectoire)

- `TRAJECTORY_TIME_HORIZON` : horizon temporel pour le calcul de la trajectoire
  - `TRAJECTORY_TYPE`: type de trajectoire, parmi les suivants:
  - 'VD' : viable avec contrôle par default ( premier contrôle viable rencontré)
  - 'VL' : Viable "lourde" : copntrôle contant par morceaux ( constant tant qu'il est viable). Nécessite l'initialisation de contrôle.
- `INITIAL_POINT` : point initial de la trajectoire, dans l'espace d'etat continu
- `INITIAL_POINT_DISCRETE` : point initial de la trajectoire, dans l'espace d'etat discrete. Uniquement pour les systemes DD
- `INITIAL_VALUE` : valeur initiale de la trajectoire, dans l'espace d'etat continu. Permet d'initialiser la trajectoire à une valeur donnée, au lieu d'un point de la grille d'etat. Uniquement pour les systemes MM
- `INITIAL_VALUE_DISCRETE` :  valeur initiale de la trajectoire, dans l'espace d'etat discrete. Permet d'initialiser la trajectoire à une valeur donnée, au lieu d'un point de la grille d'etat. Uniquement pour les systemes MM DD
- `INITIAL_CONTROL` : contrôle initial de la trajectoire, dans l'espace de controle continu. Permet d'initialiser la trajectoire à un contrôle donné, au lieu du contrôle viable par défaut. Uniquement pour les trajectoires de type "VL"
- `REAL_TIME_STEPS_PER_DISCRETE_STEP` : nombre de pas de temps réels par pas de temps discret, uniquement pour les systèmes discrets en temps. 
- `MAX_ANGLE_RADIANS` : angle maximal en radians pour les trajectoires de type "VL", uniquement pour les systèmes avec un espace de contrôle de dimension 2. Permet de limiter l'angle entre deux contrôles successifs, pour éviter des trajectoires trop "tournantes".
- `MAX_ANGLE_DEGREES` : angle maximal en degrés pour les trajectoires de type "VL", uniquement pour les systèmes avec un espace de contrôle de dimension 2. Permet de limiter l'angle entre deux contrôles successifs, pour éviter des trajectoires trop "tournantes".
- `SAVE_PICKING_STRATEGY`
- `ARE_STRATEGIES_GUARANTEED`
- `SEED`
- `TYCHE_PARAMETERS`
- `BUBBLE_RADIUS`
- `BUBBLE_INTERPRETATION`

### `TRAJECTORY_PARAMETERS[*].TYCHE_PARAMETERS`

- `DEFAULT_VALUES`
- `TYCHE_SPECIFIC_VALUES`

### `TRAJECTORY_PARAMETERS[*].TYCHE_PARAMETERS` (par entree)

- `TYCHE_DISTRIBUTION`
- `CONSTANT_TYCHE_VALUE`
- `MAX_NB_REROLLS`

## `MODEL_PARAMETERS`

- Clefs libres (non fixees dans `ParametersManager`):
  - les noms de parametres sont dynamiques
  - les valeurs peuvent etre scalaires ou listes

