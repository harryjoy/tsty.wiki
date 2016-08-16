As MongoDB is default implementation for the database in the framework, there are also some decorators that are  implemented to help in creating new mongoose.Model easily.

# Mongoose Model Decorators

### @method
Method decorator. Add new method to schema.

### @schema
Method decorator. Builds schema definition for mongoose model.

### @static
Adds new static method to schema.

### @model
Class decorator. Defines new mongoose model.

### @pre(...args)
Method decorator. Adds new pre-listener to scehma. Arguments are: name and callback for listener with any other options required.

### @post(...args)
Method decorator. Adds new post-listener to scehma. Arguments are Name and callback for listener with any other options required.

### @index(indexingObject)
Method decorator. Adds new index to mongoose schema

### @plugin(fn: Function, opts?)
Applies plugin to mongoose schema. Parameters are: `fn` for Plugin function and `opts` for Options for plugin.

### @validate(path: string, message?: string)
Method decorator. Adds new validate method to mongoose schema. Parameters are: `path` for Path on which validation needs to be applied and `message` for Message to be used when validation fails.

### @virtual(path: string, action?: string)
Adds new virtual field to schema. Parameters are: `path` for Path for new virtual field and `action` for Either "get" or "set". Default is "get".

# Example

```typescript
@model
class UsersSchema extends mongoose.Schema {
    @schema
    schema() {
        return {
            firstName: String,
            lastName: String,
            email: {
                type: String,
                lowercase: true,
                required: true,
                match: [/.+\@.+\..+/, "Please enter a valid email"]
            }
        };
    }

    @virtual("name")
    getName(): string {
        return this.firstName + " " + this.lastName;
    }

    @virtual("name", "set")
    setName(name: string) {
        var split: Array<string> = name.split(" ");
        this.firstName = split[0];
        this.lastName = split[1] || "";
    }

    @virtual("password")
    getPassword(): string {
        return this.hashedPassword;
    }

    @virtual("password", "set")
    setPassword(password: string) {
        this.hashedPassword = password;
    }

    @method
    printMe() {
        console.log(this);
    }

    @validate("email", "The specified email address is already in use.")
    validateEmail(value: string, respond) {
        this.constructor["findOne"]({
            email: value
        }, (err: any, user: IUser) => {
            if (err) throw err;
            if (user) {
                if (this.id === user.id) {
                    return respond(true);
                }
                return respond(false);
            }
            respond(true);
        });
    }

    @pre
    save(next) {
        if (!this.isNew) { return next(); }
        if (!(this.hashedPassword && this.hashedPassword.length)) {
            next(new Error("Invalid password"));
        } else {
            next();
        }
    }
}
```