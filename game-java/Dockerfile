FROM openjdk:8-jdk-alpine

WORKDIR /app

COPY game.java .

RUN javac game.java

CMD ["java", "game"]

# docker build -t game-java .                           
# docker run -it --rm game-java