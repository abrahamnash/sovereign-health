# The concept

A patient's health information is usually spread across the places that have treated them. This design turns that around. The record stays with the patient for life, and the people who care for them come to it.

## The pieces

| Piece | What it does |
| :--- | :--- |
| **The record** | One lifelong health record, kept by the patient. It is software, and the patient chooses where it runs: a computer at home, or a service they trust. |
| **The clinician's credential** | Digital proof of a current license, issued by a medical body. |
| **The patient's permission** | Says who can see or add what, and for how long. The patient can withdraw it. |
| **The way in** | A standard connection (an API) for reading and writing. Every entry is signed by whoever made it. |
| **AI tools** | Come in the same way as people do: with a credential, and with permission. |
| **Infinitezero** | If the patient opts in, a shared model visits the record and learns from it. A model update leaves. The record does not. |

A small box for the home, or a card to carry, could make this easier for people who would rather not set anything up. They are possible products, and the design does not depend on them.

```mermaid
flowchart TB
    M[Medical body] -.->|license| C([Clinician])
    P([Patient]) -->|keeps it, gives permission| R[(Lifelong record)]
    C <-->|reads and writes| R
    A([AI tool]) <-->|reads and writes| R
    R -->|model update only| Z[Infinitezero]
```

## One visit

1. The patient shares a code from their phone or card.
2. The clinician's credential shows that they are licensed.
3. The patient allows access, for this visit or for longer.
4. The clinician reads the record, then adds a signed note and a signed prescription.
5. The pharmacy checks that the prescription is genuine.
6. The patient can end the access.
7. Later, if the patient has opted in, the record's software trains the shared model and sends an update to Infinitezero.

This visit is the first thing to build. It needs only the pieces above.

## What comes after: problems of coordination

Once people can prove who they are, give permission and share a record, much of the rest is about bringing the right people, places and money together. These parts are experiments. The core works without them.

**Finding a space.** Some care needs a room and equipment. A space could show its own credentials, as a clinician does, and offer its free hours. A clinician could then see a patient near where the patient lives, without owning or leasing a clinic.

**Sharing a way of caring.** A clinician who has developed a good care protocol could publish it. Other licensed clinicians could join and provide it where they live, so good care can travel without the patient or the clinician having to.

**Automated care.** Over time, some steps of a protocol may be done by AI tools or machines in a nearby space, using the same record and the same permission. Which steps, how they are tested, and who is responsible have to be settled first.

**Paying for care.** People could pool money to cover one another, with claims checked against signed entries in the record and only the necessary details shown.

## Choices made so far

- **Visits stay off the public blockchain.** Even without names, a public trail of who saw whom could reveal something about a person's health. Permissions and visit logs stay with the record. The blockchain is for coordinating Infinitezero.
- **Use what exists.** Open health record standards, open-source record software, and the summaries that patients can already share by QR code in some places.
- **Clinics and hospitals can take part too.** The design gives patients and clinicians a direct way to work together. It does not require anyone to leave the place they work or are treated.
- **No promise of perfect privacy.** A model update can still reveal something about the data behind it. Protections reduce that risk without removing it.

## Questions still open

1. Which existing record software is the best base?
2. What happens in an emergency, or when a patient is a child or cannot decide for themselves?
3. Clinicians often have to keep their own copy of what they wrote. How should that fit with a record the patient holds?
4. What if a patient loses their device or their keys?
5. When may a space or a clinician say no?
6. Who is responsible when a shared protocol or an AI tool is wrong?
7. How can a shared pool be funded fairly? Earlier papers relied on patients being paid for taking part in training. In Infinitezero, such rewards are optional and only for enterprise use, so a pool cannot depend on them alone.
8. Which rules apply in each country, for licensing, health information, medical devices and insurance?
