# Vernam

Worried about AI breaking the computational hardness assumptions underpinning modern encryption? Try our information-theoretic security encrypted messaging protocol, Vernam.

## One Time Pad
A basic XOR between the plaintext, and truly random cipher stream produces information-theoretic security. Finding discrete logarithms or factorising integers may become easy, but your messages will never be decrypted. 

```
message ⨁ cipher stream

message: a        q        u        i        c        k          fox jumps over the lazy dog
         01100001 00100000 01110001 01110101 01101001 01100011...
cipher:  10100111 00111111 11000010 10010001 01011011 11101000...

XOR:     11000110 00011111 10110011 11100100 00110010 10001011
```

Decryption is the symmetric: `XOR ⨁ cipher = message`.

## Generating the cipher stream

Three important challenges come out of this approach
1. The cipher must be truly random
2. The cipher must be shared between all parties.
3. One bit of message requires one bit of cipherstream. 

### Cipher must be truly random
This is the most operational difficult. Most computer OSs provide True Random Number Generator (TRNG) or hardware-backed cryptographically secure pseudorandom number generator (CSPRNG). The latter is cryptographically secure, not information-theoretic security (i.e. relies on problem hardness).

**Linux**
Collects hardware entropy, but then produces a CSPRNG at `/dev/urandom` and `/dev/random`. 
```c
#include <sys/random.h>
ssize_t result = getrandom(buf, len, 0); 
```

For TRNG, we can get some via architecture specific source. For example
```rust
use std::arch::x86_64::_rdseed64_step;

#[cfg(target_arch = "x86_64")]
fn get_raw_hardware_seed() -> std::sync::mpsc::Receiver<u64> {

    let (tx, rx) = std::sync::mpsc::channel();

    std::thread::spawn(move || {
        loop {
            let mut val = 0u64;

            // Safety: RDSEED availability must be checked before calling.
            unsafe {
                if _rdseed64_step(&mut val) == 1 {
                    if tx.send(val).is_err() {
                        break;
                    }
                }
            }

            std::hint::spin_loop();
        }
    });

    rx
}
```


**Mac**

### Cipher must be shared
Sending ciphertext over non-information-secure channels leaves the Vernam cipher as weak as the underlying cryptographically secured channel. For information-theoritic security, one cannot bootstrap this way. Two systems must share ciphertext directly: phone to phone, spoken word, written down on burnt paper, etc. 


### 1:1 message:cipher
The core operational issue of using the vernam cipher comes from Shannon's optimality theorem that bounds the entropy of the cipher text needed to perfectly encrypt a message. Best case, and it is what the one time pad produces, each bit of message requires a bit of cipher text. Similarily, cipher text cannot be reused. The immediate ramifications of this is that a large quantity of truly random cipher text is both required, and securly shared between parties, but the broader difficulty is that this bound makes bootstrapping future communications impossible (i.e. share some ciphertext directly, then transmit more over the OTP-secure channel).

## Protocol
Sharing cipher entropy. Maintainting structure on the use of ciphertext. authentication. 

### Authentication
TODO. Something like a Wegman–Carter MAC.
