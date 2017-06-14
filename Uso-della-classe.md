#### Da istanziare prima di tutto

`$mbh = new MetaBoxesHandler;`

#### Impostare prima il nome del custom post type

`$mbh->setPostType('catalogue');`

#### [Facoltativo] Per trasformare il Titolo del post

#### Tipo:
* **capitalize**: converte in maiuscolo il primo carattere di ogni parola
* **uppercase**: converte tutto in maiuscolo
* **lowercase**: converte tutto in minuscolo
* **onlyfirst**: converte solo il primo carattere in maiuscolo

`$mbh->transformTextPostTitleAs('uppercase');`

#### [Facoltativo] Rimuove il codice HTML dal Titolo del Post

`$mbh->removeHTMLInPostTitle();`

#### [Facoltativo] Aggiunge il supporto per l'immagine in evidenza (nativa di Wordpress)

```
$mbh->addFeatureSupport(array(
	'featured_image' => 'Immagine',
	'set_featured_image' => 'Imposta Immagine',
	'remove_featured_image' => 'Rimuovi Immagine',
	'use_featured_image' => 'Usa Immagine',
), '<p>Descrizione immagine in evidenza.</p>');
```
#### Per aggiungere un metabox, occorre usare il metodo "add()". Il primo parametro è il nome da visualizzare nel Metabox, il secondo è un array contenente una lista di opzioni e relativi parametri.
#### E' possibile richiamarlo più volte. Ad ogni richiamo verrà creato un metabox con tutti i campi del form.

```
$mbh->add('Generali', array(
	array(
		// Obbligatorio. Nome del postmeta per il salvataggio su DB. Utilizzarlo come array quando si configura l'opzione come campo html personalizzato
		'name' => string|array,
		
		// Obbligatorio. Nome dell'etichetta del campo
		'label' => string,
		
		// Obbligatorio (solo backend). Il tipo di campo da rendirizzare. Un valore tra (input|textarea|media-upload|wp-upload-image|select|custom-html|checkbox)
		'type' => string,
		
		// Facoltativo (solo backend). Una serie di attributi HTML da aggiungere al campo ("chiave => valore")
		// funziona solo con input e textarea
		'type-attributes' => array,
		
		// Facoltativo (solo backend). Inserire una breve descrizione del campo da visualizzare nel form
		// non funziona con il tipo di campo custom-html
		'help-description' => string,
		
		// Facoltativo (default: none) (solo backend). Per la trasformazione del testo
		// un valore tra (none|capitalize|uppercase|lowercase). Funziona solo con input
		'text-transform' => string,
		
		// Facoltativo (default: false). True: salverà il postmeta in un record separato dagli altri
		'save-unique' => bool,
		
		// Facoltativo (default: false). True: manterrà tutti i tag HTML nel contenuto del campo
		'allow-html' => bool,
		
		// Obbligatorio se il tipo di campo è custom-html. Funzione anonima da eseguire.
		'custom-html' => closure,
		
		// Obbligatorio se il tipo di campo è checkbox. Vedere di seguito per esempio.
		'list-checkbox' => array,
	),

	// Alcuni esempi:
	array(
		'name' => 'original_title',
		'label' => 'Original Title',
		'type' => 'input',
		'type-attributes' => array(
			'class' => array('large-text', 'ftext'),
		),
		'help-description' => __('<strong>Facoltativo.</strong> Inserire il titolo originale del catalogo.', 'admin'),
		'text-transform' => 'capitalize',
	),
	array(
		'name' => 'producer',
		'label' => 'Produced By',
		'type' => 'textarea',
		'type-attributes' => array(
			'rows' => 5,
			'cols' => 80,
		),
		'help-description' => __('Inserire ogni voce separata da un ritorno a capo.', 'admin'),
		'required' => true, // Aggiunta nella versione 0.14
	),
	array(
		'name' => 'cast',
		'label' => 'Cast',
		'type' => 'textarea',
		'type-attributes' => array(
			'rows' => 10,
			'cols' => 80,
		),
		'help-description' => __('Inserire ogni voce separata da un ritorno a capo.', 'admin'),
		'save-unique' => true,
	),
	array(
		'name' => 'image_preview_home',
		'label' => 'Anteprima in Home',
		'type' => 'wp-upload-image',
		'image-support-size' => 'poster_orizontal', // Dalla funzione add_image_size('poster_orizontal', 1024, 577, true);
		'help-description' => '<i>Visibile in Homepage.</i><br>Dimensioni minime: 1024x577 pixel',
	),
	array(
		'name' => 'country',
		'label' => 'Country',
		'type' => 'select',
		'select-options' => array( // Come option group
			'Europe' => array(
				'Italy' => 'italy',
				'Spain' => 'spain',
			),
			'America' => array(
				'Anguilla' => 'anguilla',
				'Cile' => 'cile',
			),
		),
	),

	// Dalla v0.13 è possibile inserire più postmeta in una singola opzione.
	// Questi verrano stampati a cascata nella 2° colonna della tabella. Esempio:
	array(
		'label' => '', // Obbligatorio. String. Nome dell'etichetta del campo. E' richiesto soltanto questo parametro!
		'more-elements' => array(
			// A seguire i parametri sono esattamente come una singola opzione
			array(
				'name' => 'trailer_url',
				'label' => 'URL',
				'type' => 'input',
				'help-description' => 'Inserire l\'ID del video da Youtube o Vimeo.',
			),
			array(
				'name' => 'trailer_container',
				'label' => 'Container type',
				'type' => 'select',
				'select-options' => array(
					'Youtube' => 'youtube',
					'Vimeo' => 'vimeo',
				),
				'help-description' => 'Selezionare il contenitore da cui fa riferimento il video',
			),
		),
	),
	
	// Dalla v0.18 è possibile inserire un campo con codice html personalizzato.
	array(
		'name' => array(
			'hd_notes',
			'hd',
		),
		'label' => 'HD',
		'type' => 'custom-html',
		'custom-html' => function($fields, $values) {
			return '
			<input type="checkbox" name="'. $fields['hd'] .'" value="1"'. ($values['hd'] == '1' ? ' checked="checked"' : '') .'>
			<input type="text" name="'. $fields['hd_notes'] .'" class="regular-text" placeholder="Notes" autocomplete="off" value="'. $values['hd_notes'] .'">
			';
		},
	),
	
	// Dalla v0.19 è possibile inserire una lista di campi checkbox.
	array(
		'name' => array(
			'set_in_home_yes', // Nome del postmeta, che deve essere uguale alla chiave dell'array 'list-checkbox'
			'set_in_home_no',
		),
		'label' => 'Show in homepage',
		'type' => 'checkbox',
		'list-checkbox' => array(
			'set_in_home_yes' => array('Yes' => '1'), // Il valore di 'list-checkbox' è formato da un array chiave => valore. Il primo è l'etichetta e il secondo è il valore da salvare.
			'set_in_home_no' => array('No' => '0'),
		),
	),
));

// Questo creerà un altro Metabox sotto quello istanziato di sopra.
$mbh->add('Altre info', array(
	// Alcuni esempi:
	array(
		'name' => 'note',
		'label' => 'Note',
		'type' => 'texarea',
		'type-attributes' => array(
			'cols' => 30,
			'rows' => 30,
		),
		'help-description' => 'Campo note',
	),
));
```
#### Solo lato frontend: ritorna un array con tutti i postmeta e i loro valori salvati precedentemente.

```
$allFields = $mbh->returnAllMeta();

// Dalla 0.19.1 è stato aggiunto un parametro di tipo booleano.
// Se impostato a true, forzerà il metodo a ritornare con tutti i post
$allFields = $mbh->returnAllMeta(true);
```
