Agregaciones
[https://docs.mongodb.com/manual/aggregation/](https://docs.mongodb.com/manual/aggregation/)

[https://stackoverflow.com/questions/31643109/mongodb-aggregation-with-java-driver](https://stackoverflow.com/questions/31643109/mongodb-aggregation-with-java-driver)
 Map<Long, Integer> empCountMap = new HashMap<>();

        AggregateIterable<Document> iterable = getMongoCollection().aggregate(Arrays.asList(
                new Document("$match",
                        new Document("active", Boolean.TRUE)
                                .append("region", "India")),
                new Document("$group",
                        new Document("_id", "$" + "deptId").append("count", new Document("$sum", 1)))));

        iterable.forEach(new Block<Document>() {
            @Override
            public void apply(final Document document) {
                empCountMap.put((Long) document.get("_id"), (Integer) document.get("count"));
            }
        });




Las operaciones de agregación procesan los registros de datos y devuelven los resultados calculados. Las operaciones de agregación agrupan los valores de varios documentos juntos y pueden realizar una variedad de operaciones en los datos agrupados para devolver un solo resultado. MongoDB proporciona tres formas de realizar la agregación: el canal de agregación, la función de reducción de mapas y los métodos de agregación de propósito único.

Aggregation Pipeline

![Agregation Pipeline](https://docs.mongodb.com/manual/_images/aggregation-pipeline.bakedsvg.svg)

Map-Reduce
![Map Reduce](https://docs.mongodb.com/manual/_images/map-reduce.bakedsvg.svg)

Single Purpose Aggregation Operations
![Single Purpose Aggregation Operations](https://docs.mongodb.com/manual/_images/distinct.bakedsvg.svg)