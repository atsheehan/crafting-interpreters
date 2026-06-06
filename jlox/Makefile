SRC := $(shell find src/main/java -name '*.java')

build: $(SRC)
	javac -d build $(SRC)

run: build
	java -cp build com.craftinginterpreters.lox.Lox $(ARGS)

clean:
	rm -rf build
