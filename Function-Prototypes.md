Function prototypes function the same way in nymph as they do in C.
Except, you must declare proto.

For example:

    proto int add(long a, int hi, int b);

    int main(int argc, const char * argv[]) {

        int c = add(*a, (int)returnH(), 5);

        return 0;
    }

    int add(long a, int hi, int b) {
        return (int)a+b;
    }