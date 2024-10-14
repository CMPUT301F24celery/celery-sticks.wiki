# CRC Cards

## MainActivity
| Responsibilities | Collaborators |
| --- | ---: |
| Manages navigation within the app and the main user interface | Profile |
| Handles user sessions | Entrant |
| Displays appropriate pages based on user roles | Organizer |
| | Admin |

## Profile
| Responsibilities | Collaborators |
| --- | ---: |
| Contain and display user information based on roles | Entrant |
| Generate a profile picture from entrants profile name | Organizer |
| Manage profile picture upload and deletion for entrants | Admin |
| | Images |

## Entrant 
| Responsibilities | Collaborators |
| --- | ---: |
| Scan a QR code | QRCodeScanner |
| Ability to edit profile | Profile |
| Sign up and leave events waitlist | Waitlist |
| Ability to receive notifications | Notifications |
| Ability to confirm and deny event invitation | |

## Organizer
| Responsibilities | Collaborators |
| --- | ---: |
| Post events | Event |
| Manage facility profile | Waitlist |
| Upload event images | Images |
| Generate event QR Codes | QRCodeGenerator |
| Manage event waitlists | Profile |

## Admin
| Responsibilities | Collaborators |
| --- | ---: |
| Manage user profiles, events, images and facilities, including browsing and deletion  | Profile |
| Remove hashed QR code data | Organizer |
| | Entrant |
| | Event |
| | Images |
| | QRCode |

## Event
| Responsibilities | Collaborators |
| --- | ---: |
| Contains event details and poster | Organizer |
| Contains tentative and final attendee list | Waitlist |
| Manages Geolocation setting | LotterySystem |
| Contains optional maximum capacity | Images |
| | QRCode |
| | EventDB |
| | Geolocation |

## EventDB
| Responsibilities | Collaborators |
| --- | ---: |
| Stores event details | EventDBConnector |
| Updates event details | Event |
| Deletes event from Firebase Database |  |

## EventDBConnector
| Responsibilities | Collaborators |
| --- | ---: |
| Connects to Event Firebase Firestore Database| EventDB |

## Waitlist 
| Responsibilities | Collaborators |
| --- | ---: |
| Shows a list of entrants on waitlist | Entrant |
| Shows where entrants are joining the waitlist from (optionally) | Geolocation |
| Warns users about geolocation requirements | QRCodeScanner |

## LotterySystem
| Responsibilities | Collaborators |
| --- | ---: |
| Selects participants randomly from waitlist | Waitlist |
| Aids cancellations and no responses with reselection if necessary | Event |

## QRCode
| Responsibilities | Collaborators |
| --- | ---: |
| Contains a unique QR for an event | Event |
| | QRCodeGenerator |
| | QRCodeScanner |

## QRCodeScanner
| Responsibilities | Collaborators |
| --- | ---: |
| Checks entrants into event waitlist | QRCode |
| | Entrant |
| | Waitlist |

## QRCodeGenerator
| Responsibilities | Collaborators |
| --- | ---: |
| Generates unique QR code for organizers | QRCode |
| Connects unique QR code to an event | Organizer |
| Stores unique QR code for an event |  |

## Notifications
| Responsibilities | Collaborators |
| --- | ---: |
| Send notifications to entrants about lottery results | Organizer |
| Invites selected users to sign up for an event | Entrant |
| Sends updates if new lottery results are published for an event | Event |

## Images
| Responsibilities | Collaborators |
| --- | ---: |
| Stores profile and event images | ImageManager |
|  | Entrant |
|  | Organizer |
|  | Event |

## ImageManager
| Responsibilities | Collaborators |
| --- | ---: |
| Uploads images | Images |
| Deletes images | Event |
| Displays images | Profile |

## Geolocation
| Responsibilities | Collaborators |
| --- | ---: |
| Verifies entrant location for event waitlist signup | Entrant |
| To be recorded based on event geolocation settings | Event |

## Map 
| Responsibilities | Collaborators |
| --- | ---: |
| Displays map where entrants joined the waitlist from | Geolocation |
| | Event |
| | Waitlist |
| | Entrant | 

## Login
| Responsibilities | Collaborators |
| --- | ---: |
| Display a login form | MainActivity |
| Allows users to select role(s) | Entrant |
| Accept and validate user input | Organizer |
| Facilitate validated users to the appropriate page based on role | Admin |