# Password Attacks

## Objective
To understand password security testing and password hash cracking.

## Tools
- Hydra
- John the Ripper

## Hydra
Hydra is a password-testing tool used to assess authentication security across supported network services.

An SSH password-testing attempt was prepared against the authorised Metasploitable2 lab.

## John the Ripper
John the Ripper is a password security auditing tool used to identify weak passwords through hash cracking.

A SHA-512 password hash was generated for a controlled test. The cracking demonstration was attempted, but successful recovery was not verified.

## Mitigation
- Use strong, unique passwords.
- Enable multi-factor authentication.
- Implement account lockout and rate limiting.
- Use SSH keys where appropriate.
- Store passwords using secure salted hashing algorithms.

## Conclusion
This exercise introduced password auditing tools and the importance of strong authentication.
