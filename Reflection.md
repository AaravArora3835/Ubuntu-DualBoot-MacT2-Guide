# What I learned

I worked on this from October 30 to November 2, 2025.

## The hardest part

Even with Secure Boot off, the rEFInd installer still failed, because SIP was blocking it from writing to the EFI partition. They're two separate protections. Secure Boot decides what the Mac is allowed to start, and SIP decides what can change system files once macOS is running. Sorting that out took several trips back into Recovery Mode. It was the first time I'd dealt with security at the firmware level.

## What I got better at

- Partitioning a drive by hand and knowing what each partition is for
- Using the EFI boot order to decide which system loads first
- Finding out which driver a piece of hardware needs
- Writing down what I changed so I could undo it

## The risks I took

| Change | What could go wrong | What I did about it |
|---|---|---|
| Turned off Secure Boot | Anyone with the laptop can boot whatever they want | Accepted it, because Ubuntu won't boot without it |
| Turned off SIP | Malware on macOS could change system files | Planned to turn it back on after the install |
| Repartitioned the drive | Losing macOS | Backed up with Time Machine first |

The firmware password was off too, which leaves the same gap as Secure Boot.

## What I'd do differently

- Test the keyboard and trackpad on the live USB before installing anything.
- Download the drivers ahead of time, since the Mac has no Wi-Fi right after the install.
- Record my terminal with `script`. The ISO checksum output never made it into these notes.
- Make a checklist for testing everything after the install.
