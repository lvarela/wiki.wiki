### Atoms
```
(def myatom (atom {}))

;You can create a map body template

(def myatom (atom {

:Meta {
       :SenderUniqueID "91827111"       
     }
     :Header 
      {
      :InvoiceHeader 
       {}
      :LineItem []}))

;Fill the LIneItem array with a collection of maps from another atom
(swap! myatom assoc :LineItem @line-array)


;With data from a table...
(let [line-data (jdbc/query db-spec ["SELECT * FROM table"])

;..you can fill the line-array atom
 (doseq [line line-data]     
                 (add-line! {     
                   :InvoiceLine {              
                   :LineSequenceNumber i   
                   :ApplicationId      "8374893874"
                   :BuyerPartNumber    (-> line :item_number)
                   :VendorPartNumber   (-> line :vendor_item_number)
                   :InvoiceQty         (-> line :qty)
                   :InvoiceQtyUOM      "EA"                                 
                   :OrderQty           (-> line :qty)}}))

(defn add-line! [line-item]
   (swap! line-array conj line-item)

;Convert to JSON is ezpz with cheshire
(println (json/generate-string @myatom))

```
