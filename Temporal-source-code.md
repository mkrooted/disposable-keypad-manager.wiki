// Example program
#include <iostream>
#include <string>
#include <vector>
using namespace std;

// Represent one byte of key
// If not keybyte.available, there is no more bytes in passphrase
struct KeyByte {
    char byte;
    bool available;
    
    KeyByte() {
        available = false;
    }
    KeyByte(char b) {
        available = true;
        byte = b;
    }
}

// Represents one passphrase - array of bytes
// Responsible for providing individual bytes or whole phrase
class Pasphrase {
    string data;
    unsigned int keylen;
    unsigned int bytes_used;
public:
    Passphrase(string phrase) {
        data = phrase;
        bytes_used = 0;
        keylen = phrase.length();
    }
    
    char get_next_byte() {
        if (bytes_used >= keylen) {
            return KeyByte(); // No more bytes! 
        }
        return data[bytes_used++];
    }
    
    string get_bytes() {
        bytes_used = keylen;
        return data.substr(bytes_used);
    }
    
    string get_bytes(unsigned int n) {
        bytes_used += n;
        return data.substr(bytes_used, n);
    }
    
    bool available() {
        return bytes_used < keylen;
    }
    
    void reset() {
        bytes_used = 0;
    }
};

// Manager for keyphrases
// Responsible for storing all keys
class Keypad{
    vector<Passphrase> keys;
    unsigned int keypad_size;
    unsigned int keys_used;
public:
    Keypad(vector<Passphrase> copy_from) {
        keys_used = 0;
        keys = vector<Passphrase>(copy_from);
        keypad_size = keys.size();
    }
    
    char get_next_byte() {
        return keys[keys_used].get_next_byte();
    }
    
    void load_next_key() {
        keys_used++;
    }
    
    Passphrase get_next_key() {
        return keys[keys_used++];
    }
};

class Encrypter {
    Keypad keypad;
public:
    Encrypter (Keypad k) {
        keypad = k;
    }
    
    string encrypt(string data) {
        int len = data.length();
        string encrypted;
        
        for (int i=0; i<len; i++) {
            encrypted += data[i]
        }
        
        return encrypted;
    }
}

int main()
{
  
}
