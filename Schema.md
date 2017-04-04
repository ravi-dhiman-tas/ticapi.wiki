## Task Schema

`taskSchema = mongoose.Schema({
    seq: {
        type: Number,
        default: 0
    },
    valid: {
        type: Boolean,
        default: true
    },
    name: {
        type: String,
        required: true
    },
    status: {
        type: Number,
        default: 0
    },
    description: {
        type: String,
    },
    user_id: {
        type: String,
        required: true
    },
    project_id: {
        type: String,
        required: true
    },
    create_date: {
        type: Date,
        default: Date.now
    }
})`

***

## Project Schema

`projectSchema = mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    project_initial: {
        type: String,
        required: true
    },
    description: {
        type: String,
    },
    user_id: {
        type: String,
        require: true
    },
    valid: {
        type: Boolean,
        default: true
    },
    create_date: {
        type: Date,
        default: Date.now
    }
})`

***