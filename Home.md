# POKEDEX

## 1. Creación de proyecto

- Nombre Pokedex
- Quitar pruebas unitarias
- Elegir equipo personal
- Agregar icono "PokemonIcon"

## 2. Storyboard

- Crear navigation controller, view controller y unir con segue
- Crear archivos ListViewController y DetailViewController
- Asignar clases a objetos en storyboard

## 3. Objeto pokemon

- Crear archivo "Pokedex"

```swift
class Pokedex: Codable {
    let pokemon: [Pokemon]    
}

class Pokemon: Codable {
    let number: Int
    let name: String
    let image: String
    let type: [String]
}
```

## 4. Load Data

- Agregar variable de pokedex

```swift
var pokedex: Pokedex?
```

- Agregar metodo de load data

```swift
func loadData() {
    let url = URL(string: "https://www.json-generator.com/api/json/get/bUmYTMNgWG?indent=2")!
    let jsonData = try! Data(contentsOf: url)
    pokedex = try! JSONDecoder().decode(Pokedex.self, from: jsonData)
    print(pokedex?.pokemon)
}
```

- Llamar desde view did load

## 5. Vista Lista

```swift
override func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    return pokedex?.pokemon.count ?? 0
}
    
override func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    let pokemon = pokedex!.pokemon[indexPath.row]
    let cell = UITableViewCell(style: .default, reuseIdentifier: "PokemonCell")
    cell.textLabel?.text = "\(pokemon.number). \(pokemon.name)"
    return cell
}
```

- agregar `tableView.reloadData()` en loadData()

## 6. Pasar data a vista detale

- Agregar nombre a segue "Pokemon"
- Agregar variable de pokemon en DetailviewController

```swift
var pokemon: Pokemon!
```

- Agregar detección de selección de celda

```swift
override func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    let pokemon = pokedex!.pokemon[indexPath.row]
    performSegue(withIdentifier: "Pokemon", sender: pokemon)
}
```

- Enviar datos de vista a vista

```swift
override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
    let destination = segue.destination as! DetailViewController
    destination.pokemon = sender as! Pokemon
}
```

## 7. Vista detalle
  
- Agegar imageView y nameLabel a storyboard y jalar a viewController

```swift
override func viewDidLoad() {
    super.viewDidLoad()

    nameLabel.text = "\(pokemon.number). \(pokemon.name)"
        
    let imageUrl = URL(string: pokemon.image)!
    let imageData = try! Data(contentsOf: imageUrl)
    imageView.image = UIImage(data: imageData)
}
```

## 8. QR

- Jalar librería QR
- Agregar botón a storyboard y jalar a viewController

```swift
@IBAction func scanQR(_ sender: Any) {
    QRCode.scan(from: self) { (code) in
        let number = Int(code)!-1
        let pokemon = self.pokedex!.pokemon[number]
        self.performSegue(withIdentifier: "Pokemon", sender: pokemon)
    }
}
```

- Dar permiso de cámara (para identificar Pokemon)
