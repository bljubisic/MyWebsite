---
date: 2023-03-18 15:20
description: QuickToDo Core Data explained.
tags: CoreData, RxSwift, MVVM, Swift, iOS
---
#  QuickToDo CoreData + Rx + MVVM

## Part 1: Core Data

I have already started writing about new version of the QuickToDo app but, with all things happening in private life, moving to Germany, starting new job and trying to accommodate all of that in the same time, I had not much time left to work on this. Fortunately I have created substantial part of the app already. I will write more about those parts of the application: MVVM and RxSwift integration, including CoreData modifications.

First of all I have decided to use RxSwift implementation of frp paradigm. With that came the decision to use MVVM as way to organise the code. I will try to explain in details how I use those two paradigms together. But, before all of that I would like to write more about CoreData modifications.

First of all, there is an understanding that Rx should be used in Model section of app and as such, it is not directly visible in View section. Connection points between Model and View is ModelView which is subscribed to signals coming from Model and translate those to regular output variables consumable by View. Also, there is an understanding that View will never directly converse with Model, the connection should only be through ViewModel.

![image scheme](/Images/QuickToDoScheme.png)


This is very simplified architecture sketch for the app. I will first try to describe the data model for the app. Whole source code can be found here.

```swift
public struct Item: Codable{
    let name: String
    let count: Int
    let uploadedToICloud: Bool
    let done: Bool
    let shown: Bool
    let createdAt: Date
}

extension Item {
    init() {
        name = ""
        count = 0
        uploadedToICloud = false
        done = false
        shown = false
        createdAt = Date()
    }
}
```
Item object


As you can see here, Item is the focal point for QuickToDo app. Extension is added just to keep both initialisers for struct, one with variables and one empty, which will be used to create Item with default values. All properties of the structure are read only, and this was done on purpose, because I am using lenses to do updates to Item, as displayed here:
```swift
struct Lens<Whole, Part> {
    let get: (Whole) -> Part
    let set: (Part, Whole) -> Whole
}
```
Lens definition

    
I would like to go into more details of the Core Data part. The most important parts are hidden in ManagedObjectTypeProtocol.swift file within CoreData folder. Here is the code explained:
```swift
public protocol ManagedObjectType: class {
    static var entityName: String { get }
    static var defaultSortDescriptors: [NSSortDescriptor] { get }
}

extension ManagedObjectType {
    public static var defaultSortDescriptors: [NSSortDescriptor] {
        return []
    }
    
    public static var sortedFetchRequest: NSFetchRequest<NSFetchRequestResult> {
        let request = NSFetchRequest<NSFetchRequestResult>(entityName: entityName)
        request.sortDescriptors = defaultSortDescriptors
        return request
    }
}

extension ManagedObjectType where Self: ManagedObject {
    public static func findOrCreateInContext(moc: NSManagedObjectContext, matchingPredicate predicate:NSPredicate, configure: (Self) -> ()) -> Self {
        guard let obj = findOrFetchInContext(moc: moc, matchingPredicate: predicate) else {
            let newObject: Self = moc.insertObject()
            configure(newObject)
            return newObject
        }
        return obj
    }
    
    public static func findOrFetchInContext(moc: NSManagedObjectContext, matchingPredicate predicate: NSPredicate) -> Self? {
        guard let obj = materializedObjectInContext(moc: moc, matchingPredicate: predicate)
            else {
                return fetchInContext(context: moc) { request in
                    request.predicate = predicate
                    request.returnsObjectsAsFaults = false
                    request.fetchLimit = 1
                    }.first
        }
        return obj
    }
}

extension ManagedObjectType where Self: ManagedObject {
    public static func materializedObjectInContext(moc: NSManagedObjectContext, matchingPredicate predicate:NSPredicate) -> Self? {
        for obj in moc.registeredObjects where !obj.isFault {
            guard let res = obj as? Self, predicate.evaluate(with: res)
                else { continue }
            return res
        }
        return nil
    }
}

extension ManagedObjectType where Self: ManagedObject {
    public static func fetchInContext(context: NSManagedObjectContext, configurationBlock: (NSFetchRequest<NSFetchRequestResult>) -> () = {_ in }) -> [Self] {
        let request = NSFetchRequest<NSFetchRequestResult>(entityName: Self.entityName)
        configurationBlock(request)
        guard let result = try! context.fetch(request) as? [Self]
            else {
                fatalError("Fetched object have wrong type")
        }
        return result
    }
}
```
Managed Object Type Protocol

Now, this ManagedObjectType is actually used when defining real Item Managed Object:

```swift
public final class ItemMO: ManagedObject {
    
    @NSManaged public private(set) var completed: Bool
    @NSManaged public private(set) var count: Int
    @NSManaged public private(set) var lastused: Date
    @NSManaged public private(set) var used: Bool
    @NSManaged public private(set) var word: String
    @NSManaged public private(set) var uploadedToICloud: Bool
    
    public static func insertIntoContext(moc: NSManagedObjectContext, item: Item) -> ItemMO {
        let localItemMO: ItemMO = moc.insertObject()
        localItemMO.completed = item.done
        localItemMO.count = item.count
        localItemMO.lastused = Date()
        localItemMO.used = item.shown
        localItemMO.word = item.name
        localItemMO.uploadedToICloud = item.uploadedToICloud
        _ = moc.saveOrRollback()
        return localItemMO
    }
    
    public static func updateIntoContext(moc: NSManagedObjectContext, item: Item) -> (ItemMO?, Bool) {
        let predicate: NSPredicate = NSPredicate(format: "%K == %@", "word", item.name)
        let oldItemMOWrapped: ItemMO? = ItemMO.findOrFetchInContext(moc: moc, matchingPredicate: predicate)
        guard let oldItemMO = oldItemMOWrapped else {
            return (nil, false)
        }
        oldItemMO.completed = item.done
        oldItemMO.count = item.count
        oldItemMO.lastused = Date()
        oldItemMO.used = item.shown
        oldItemMO.word = item.name
        oldItemMO.uploadedToICloud = item.uploadedToICloud
        let returnValue = moc.saveOrRollback()
        return(oldItemMO, returnValue)
    }
}

extension ItemMO: ManagedObjectType {
    public static var entityName: String {
        return "Item"
    }
    
    public static var defaultSortDescriptors: [NSSortDescriptor] {
        return [NSSortDescriptor(key: "lastused", ascending: false)]
    }
}
```

You can see that by using ManagedObjectType, you now have fetchInContext and findOrCreateInContext methods. Right now they are simple, but this is the place where you can add caching and all other fancy stuff from Core Data. Using the CoreData like this, you are using typed Entity and not generic Entity created using the String denominator. This change would prompt compiler errors if used incorrectly. Otherwise, if for example entity name is misspelled compiler would not register that error, but it will be present in run time. With all of these changes, it is very straight forward to write CoreDataModel.swift which can be seen in GitHub.
