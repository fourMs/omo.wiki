This wiki documents the code repository for [Oslo Mobile Orchestra (OMO)](https://www.uio.no/ritmo/english/research/labs/fourms/research/projects/omo/), a multi–human–multi–machine approach to musicking.

- Live hub: [fourms.github.io/omo/](https://fourms.github.io/omo/)
- Repo: [github.com/fourMs/omo](https://github.com/fourMs/omo/)

## About OMO

Oslo Mobile Orchestra (OMO) is an ad-hoc ensemble of students and researchers from the University of Oslo and the Norwegian Academy of Music. It was founded in 2009 as the Oslo iPhone Ensemble and renamed in 2012 when patches began working across iOS and Android.

OMO treats mobile phones as real-time instruments, not as controllers or music production devices. The ensemble works by three rules:

- Sound comes from the phones, and the ensemble generally does not use external amplification
- Performers embrace the digital possibilities of the medium (sensors, synthesis, shared timing)
- Playing together is a social activity, including listening, and ensemble roles matter

The repository holds the browser-based collection of instruments for OMO workshops and performances. The instruments are Web Audio apps that run in the browser on participants' own phones, succeeding the earlier PureData patches that were deployed via MobMuPlat.

New performers are welcome. The [OMO project page](https://www.uio.no/ritmo/english/research/labs/fourms/research/projects/omo/) has background, history, and contact details.

## Wiki pages

| Page | Topic |
|------|--------|
| [App catalog](App-Catalog) | Every instrument with synthesis role, sensors, and what it teaches (50 apps) |
| [Learning with OMO](Learning-with-OMO) | The instruments as live demos of *Sensing Sound and Music* concepts |
| [Micromotion & Sonification](Micromotion-and-Sonification) | Inverse instruments, the standstill workshop, sonification principles |
| [Workshop guide](Workshop-Guide) | Before the room, 45 min script, troubleshooting |
| [Browsers & hardware](Browsers-and-Hardware) | iOS / Android, sensors, volume |
| [Ensemble sync](Ensemble-Sync) | Conductor, Firefly, Harmonizer |
| [Architecture](Architecture) | Shared code, PWA, offline cache |

In-repo copies: [`docs/CATALOG.md`](https://github.com/fourMs/omo/blob/main/docs/CATALOG.md) · [`docs/WORKSHOP-GUIDE.md`](https://github.com/fourMs/omo/blob/main/docs/WORKSHOP-GUIDE.md)

## In every app

- Learn: instructions overlay
- QR: share this instrument's URL
- Audio on/off: unlock Web Audio (required on iOS)
