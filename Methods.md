# HTTP Methods

Er zijn verschillende HTTP-methoden die je kunt gebruiken om informatie naar de server te sturen. In dit geval heb ik een aantal van deze methoden gebruikt: POST & GET. Elk van deze methoden kan worden gebruikt om een verzoek te doen aan de server. Hieronder zal ik elk verzoek bespreken.

### Voor het ophalen van de data van client side heb ik post gebruikt. Deze daterange stuur ik weer door naar mijn Database. 
```
// Route voor het verwerken van het verzenden van de date range
app.post("/submit-date-range", async (req, res) => {
  try {
    const dateRange = req.body; // Haal de date range op uit het request body
    const dbo = client.db("fancy-datepicker"); // Haal de database op van de client
    console.log("Received date range:", dateRange);

    // Voeg de date range toe aan de "reserved-dates" collectie
    const reservedDate = await dbo
      .collection("reserved-dates")
      .insertOne({ dateRange });
    console.log("Date inserted:", reservedDate);
    res.send("Success"); // Stuur een response terug naar de client
  } catch (error) {
    console.error("Failed to insert document:", error);
    res.status(500).send("Error inserting document");
  }
});
```
### Voor het ophalen van de ingevoerde date ranges heb ik GET gebruikt. Deze pagina is bedoeld voor de admin die op deze manier een overzicht heeft van alle boekingen

```
// Home page rendering
app.get("", async (req, res) => {
  try {
    const client = await MongoClient.connect(uri);
    const db = client.db(dbName);
    const collection = db.collection(collectionName);
    const dates = await collection.find().toArray();
    res.render("admin.ejs", { dates: dates, name: "" });
    client.close();
  } catch (error) {
    console.error(error);
    res.status(500).send("Internal Server Error");
  }
});
```





```