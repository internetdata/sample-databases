# IP Place

The venue each IP range serves, from airports and hotels to stadiums and campuses, with its name, brand, coordinates and how exact they are, city, region and country, an airport's IATA code and a confidence.

| Field | Value |
| --- | --- |
| ID | `ip_place_v1` |
| Formats | `csvgz`, `mmdb` |
| Update frequency | Daily |
| Full database | 1,443,479 entries, 41.2 MB as CSV and 103 MB as MMDB, on 2027-01-01 |
| This sample | 100 rows from the 2027-01-01 build |
| License | This sample: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The full database: licensed per database, [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=IP+Place+Database+evaluation&products=IP+Place+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ip-place) |
| Docs | [docs.internetdata.io/database/ip-place](https://docs.internetdata.io/database/ip-place?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ip-place) |

## Files

- [`ip_place_v1.sample.csv`](ip_place_v1.sample.csv): the rows as plain CSV, which GitHub shows as a table
- [`ip_place_v1.sample.csv.gz`](ip_place_v1.sample.csv.gz): the same rows gzipped, as the full database ships
- [`ip_place_v1.sample.mmdb`](ip_place_v1.sample.mmdb): the same rows as an MMDB, to look up by IP address

## Overview

Ranges that serve one place, each with the kind of place, its name and brand, its coordinates and how exact they are, its city, region and country, an airport's IATA code and a confidence. Airports, hotels, stadiums, convention centers, malls, campuses, museums, restaurants and offices are in one file, IPv4 and IPv6 together, with Wi-Fi on aircraft and ships.

`category` is the kind of place, such as `airport`, `hotel`, `stadium` or `conference_center`, one of the values listed with the columns. `name` is the place's name and `brand` the chain it belongs to. `city`, `region` and `country` are the place's, or the range's own where the place's aren't known. `iata` is an airport's three-letter IATA code, empty for any other place.

`latitude` and `longitude` say where the place is, and `coord_precision` says what they point at. `place` is the place itself and `address` is its street address, so both put you at the building. `postal_code` and `city` are the center of the place's postal code or city, for a place whose address isn't known. If you draw places on a map or measure a distance to them, filter on `place` and `address`. If you only need the area, every row but a moving one has a point.

`in_flight` is Wi-Fi on an aircraft and `at_sea` Wi-Fi on a ship, so their rows carry no name, coordinates, city or country. `hotspot` is a venue's guest Wi-Fi gateway whose venue isn't named. Places of worship (`mosque`, `church`, `synagogue`, `temple` and `place_of_worship`), schools from preschool to high school, hospitals, clinics, dentists and nursing homes, police and fire stations, prisons and military bases, and government offices, courthouses, embassies and post offices each have a category. A row names the place, never anyone on its network.

`confidence` is how certain it is that the range serves the place: `high` when it surely does, and `medium` when it likely does. Filter on `high` where a false positive costs you more than a miss.

The lookup API answers it too. From Starter, an address lookup's `is_place` says whether the address's range serves a place. From Scale, `place` names it with these columns, less the coordinates. Max adds `latitude`, `longitude` and `coord_precision`; the first two are `null` for a place that moves.

## Fields

### CSV (`csvgz`)

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `start_ip` | `ipaddress` | Start IP of the IP range. | `1.1.176.89` |
| `end_ip` | `ipaddress` | End IP of the IP range. | `1.1.176.89` |
| `category` | `string` | Kind of place the range serves. Values are listed below. | `government_office` |
| `name` | `string` | Name of the place, empty where it is not known or the place moves. | `Office of Transport and Traffic Policy a...` |
| `brand` | `string` | Brand or chain the place belongs to, empty where none is known. | `Ethan Allen` |
| `latitude` | `float` | Latitude of the place, as exact as coord_precision says; empty for a place that moves. | `13.75398` |
| `longitude` | `float` | Longitude of the place, as exact as coord_precision says; empty for a place that moves. | `100.50144` |
| `coord_precision` | `string` | What latitude and longitude point at. Values are listed below; empty for a place that moves. | `city` |
| `city` | `string` | City of the place, or of the range where the place's own is not known; empty for a place that moves. | `Bangkok` |
| `region` | `string` | Region (state/province) name of the city, if any; empty for a place that moves. | `Bangkok` |
| `country` | `string` | ISO 3166 country code of the place, or of the range where the place's own is not known; empty for a place that moves. | `TH` |
| `iata` | `string` | IATA code of an airport; empty for any other place. |  |
| `confidence` | `string` | How sure we are that the range serves the place. Values are listed below. | `high` |

`category` is one of:

| Value | Description |
| --- | --- |
| `airport` | An airport's terminals and grounds: the network the airport runs or one registered for it. |
| `hotel` | A hotel, motel, resort, inn, hostel or bed and breakfast. |
| `campground` | A campground, caravan park or RV park. |
| `train_station` | A railway or subway station. |
| `bus_station` | A bus or coach station. |
| `ferry_terminal` | A ferry or cruise terminal, or a port's passenger terminal. |
| `in_flight` | Wi-Fi on board aircraft, which moves with the plane. |
| `at_sea` | Connectivity on board ships, yachts and cruise liners and on offshore platforms. |
| `stadium` | A stadium, arena, ballpark or racetrack. |
| `conference_center` | A convention, exhibition, congress or conference center. |
| `casino` | A casino or gaming resort. |
| `theater` | A theater, opera house or concert hall. |
| `cinema` | A cinema or movie theater. |
| `event_venue` | A venue hired for events: a banquet or wedding hall, a fairground, an event space. |
| `museum` | A museum or gallery open to visitors. |
| `zoo` | A zoo or wildlife park. |
| `aquarium` | A public aquarium. |
| `botanical_garden` | A botanical garden or arboretum. |
| `theme_park` | A theme or amusement park. |
| `water_park` | A water park. |
| `ski_resort` | A ski resort or ski area. |
| `golf_course` | A golf course or golf and country club. |
| `attraction` | A landmark or tourist attraction: a tower, a monument, a historic site open to visitors. |
| `gym` | A gym or fitness club. |
| `sports_center` | A sports or leisure center, a sports club's grounds or a swimming pool. |
| `shopping_mall` | A shopping mall, shopping center or outlet center. |
| `retail` | A shop or department store not named by a narrower category. |
| `grocery_store` | A supermarket or grocery store. |
| `convenience_store` | A convenience store, including one at a gas station. |
| `pharmacy` | A pharmacy or drugstore. |
| `home_improvement` | A hardware, home improvement or garden store. |
| `car_dealer` | A car, motorcycle or RV dealership. |
| `car_services` | A garage, car wash, tire shop or gas station's service bay. |
| `market` | A market hall or farmers' market. |
| `restaurant` | A restaurant, fast food or takeaway. |
| `bar` | A bar, pub or brewery taproom. |
| `coffee_shop` | A coffee shop, cafe or tea house. |
| `internet_cafe` | An internet cafe, net bar or PC room, which rents computers and internet access by the hour. |
| `bakery` | A bakery or patisserie. |
| `nightclub` | A nightclub or dance club. |
| `bank` | A bank or credit union branch. |
| `real_estate` | A real estate agency or property office. |
| `veterinary` | A veterinary clinic or animal hospital. |
| `laundromat` | A laundromat or dry cleaner. |
| `self_storage` | A self storage facility. |
| `personal_care` | A hair or beauty salon, barber, spa or nail salon. |
| `hospital` | A hospital, or a health system's network serving its hospitals. |
| `clinic` | A medical clinic or doctor's office: urgent care, imaging, a laboratory, eye or mental health care. |
| `dentist` | A dental practice. |
| `nursing_home` | A nursing home, retirement home or assisted living facility. |
| `university` | A university, college or other higher education campus. |
| `school` | A school below university, a preschool to a high school, or a school district's network serving its schools. |
| `library` | A public, national or academic library. |
| `research_institute` | A research institute or laboratory. |
| `community_center` | A community, civic or cultural center, or a public hall. |
| `mosque` | A mosque or Islamic center. |
| `church` | A Christian church, cathedral or chapel. |
| `synagogue` | A synagogue or Jewish congregation's building. |
| `temple` | A Hindu, Buddhist, Jain or Sikh temple, a gurdwara included. |
| `place_of_worship` | Any other place of worship, or one whose faith its name does not say. |
| `police_station` | A police station or sheriff's office, or a police force's network serving its stations. |
| `prison` | A prison, jail or correctional facility, or a prison system's network serving them. |
| `military_base` | A military base or installation, or an armed force's network serving its bases. |
| `fire_station` | A fire station, or a fire department's network serving its stations. |
| `courthouse` | A courthouse or court. |
| `government_office` | A government building: a city or town hall, a ministry's, agency's or department's office, a licensing, tax or social services office, or a government's network serving its offices. |
| `embassy` | An embassy, consulate or diplomatic mission. |
| `post_office` | A post office, or a postal service's network serving its offices. |
| `public_space` | Public Wi-Fi a city or town runs in its streets, squares, parks or transit. |
| `coworking_space` | A coworking space or serviced office center. |
| `training_center` | A training center, language school or driving school for adults. |
| `business_services` | A professional firm's office: a law or accounting firm, an insurance, mortgage or staffing agency, an advertising, architecture or engineering firm. |
| `home_services` | A home services company's office: a plumber, electrician, roofer, landscaper, mover, or a heating and cooling or pest control company. |
| `travel_agency` | A travel agency or tour operator. |
| `car_rental` | A car or truck rental office. |
| `hotspot` | A public Wi-Fi network at a venue whose name and kind are not known. |

`coord_precision` is one of:

| Value | Description |
| --- | --- |
| `place` | The place's own point on the map. |
| `address` | The street address the place is registered at, or a number close by on its street. |
| `postal_code` | The center of the place's postal code. |
| `city` | The center of the city in the city column. |

`confidence` is one of:

| Value | Description |
| --- | --- |
| `high` | We are sure the range serves the place. |
| `medium` | The range likely serves the place, less certainly than a high range. |

### MMDB (`mmdb`)

Each record is looked up by IP address and holds:

| Name | Type | Description | Example |
| --- | --- | --- | --- |
| `category` | `string` | Kind of place the range serves. Values are listed below. | `government_office` |
| `name` | `string` | Name of the place, empty where it is not known or the place moves. | `Office of Transport and Traffic Policy a...` |
| `brand` | `string` | Brand or chain the place belongs to, empty where none is known. | `Ethan Allen` |
| `latitude` | `float` | Latitude of the place, as exact as coord_precision says; empty for a place that moves. | `13.75398` |
| `longitude` | `float` | Longitude of the place, as exact as coord_precision says; empty for a place that moves. | `100.50144` |
| `coord_precision` | `string` | What latitude and longitude point at. Values are listed below; empty for a place that moves. | `city` |
| `city` | `string` | City of the place, or of the range where the place's own is not known; empty for a place that moves. | `Bangkok` |
| `region` | `string` | Region (state/province) name of the city, if any; empty for a place that moves. | `Bangkok` |
| `country` | `string` | ISO 3166 country code of the place, or of the range where the place's own is not known; empty for a place that moves. | `TH` |
| `iata` | `string` | IATA code of an airport; empty for any other place. |  |
| `confidence` | `string` | How sure we are that the range serves the place. Values are listed below. | `high` |

## The full database

The full database needs a license: [request an evaluation](https://internetdata.io/contact?purpose=evaluation&subject=IP+Place+Database+evaluation&products=IP+Place+Database&utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ip-place) to test the whole file first. With a licensed API key:

```bash
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=ip_place_v1&format=csvgz" \
  -o "ip_place_v1.csv.gz.new" && mv "ip_place_v1.csv.gz.new" "ip_place_v1.csv.gz"
curl -fL -H "Authorization: Bearer $APIKEY" \
  "https://internetdata.io/api/v2/database/download?id=ip_place_v1&format=mmdb" \
  -o "ip_place_v1.mmdb.new" && mv "ip_place_v1.mmdb.new" "ip_place_v1.mmdb"
```

Today's sample is on [its page](https://internetdata.io/databases/ip-place?utm_source=github&utm_medium=referral&utm_campaign=sample-databases&utm_content=ip-place), cut from the latest build.

Back to [all InternetData sample databases](../).
